## Categories helpers RPC functions

These helpers use the generated `Database` types (`supabase gen types typescript`) and your initialized Supabase client.
```
import { supabase } from '@/shared/api/supabaseClient';
import type { Database } from '@shared/api/database.types';

type Public = Database['public'];
export type Category = Public['Tables']['categories']['Row'];
```
#### `getRootCategories()`
**Signature**
```
async function getRootCategories(): Promise<Category[]>
```
**Purpose**  
Return **top-level** categories only (where `parent_id IS NULL`), ordered for navigation and stable display.

**Data source**  
`public.categories`.

**Implementation**
```
export async function getRootCategories() {
  const { data, error } = await supabase
    .from('categories')
    .select('*')
    .is('parent_id', null)
    .order('order_hint', { ascending: true })
    .order('name', { ascending: true });
  if (error) throw error;
  return data as Category[];
}

```
**Ordering**
1. `order_hint ASC` — manual menu ordering.
2. `name ASC` — consistent tiebreaker for UX.
**Returns**
- `Category[]` — may be an empty array if no root categories exist.
**RLS & Security**
- Anonymous read allowed by policy; safe for client usage.
**Examples**
```
// 1) Build top nav / mega-menu roots
const roots = await getRootCategories();

// 2) Render a sitemap section
return (
  <ul>
    {roots.map(r => (
      <li key={r.id}><a href={`/c/${r.slug}`}>{r.name}</a></li>
    ))}
  </ul>
);

```

#### `getCategoryBySlug(slug)`

**Signature**
```
async function getCategoryBySlug(slug: string): Promise<Category | null>
```
**Purpose**  
Fetch a single category by its unique `slug`. Useful for routing (e.g., `/c/:slug`) and for deriving related queries (children, breadcrumbs, catalog).

**Data source**  
`public.categories` (read-only on the client under our RLS/grants).

**Implementation**
```
export const getCategoryBySlug = async (slug: string) => {
  const { data, error } = await supabase
    .from('categories')
    .select('*')
    .eq('slug', slug)
    .maybeSingle();
  if (error) throw error;
  return data as Category | null;
}

```

**Arguments**
- `slug` — string, URL-friendly unique identifier of the category.
**Returns**
- `Category | null`
    - `Category` is the exact row type from `Database['public']['Tables']['categories']['Row']`.
    - `null` if nothing matches the slug
**RLS & Security**
- Works with the anonymous client because `categories` has a public read policy + grants for anon/auth.
**Examples**
```
const category = await getCategoryBySlug(params.categorySlug);
if (!category) /* 404 */;

```


## Categories: children, subtree, breadcrumbs
#### getCategoriesTree

**Signature**
```
export interface CategoryTree {
	id: string;
	name: string;
	slug: string;
	parentId: string | null;
	orderHint: string;
	depth: number;
	rootId: string;
	rootName: string;
	rootSlug: string;
	children: CategoryTree[];
}

async function getCategoryTree(): Promise<CategoryTree[]>
```
**Purpose**  
Fetch a **full tree** categories

**Data source**  
RPC `public.get_all_categories_tree()` (server-side recursive CTE). Exposed to anon/auth for read. Returns the entire forest of categories (all roots and their descendants) in the correct order. Roots have parent_id IS NULL. 

**Implementation**
```
// DTO RPC
export type CategoryTreeDTO =
  Public['Functions']['get_all_categories_tree']['Returns'][0]; 

export interface CategoryTree {
  id: string;
  name: string;
  slug: string;
  parentId: string | null; // root = null
  orderHint: string;       
  depth: number;
  rootId: string;
  rootName: string;
  rootSlug: string;
  children: CategoryTree[];
}

export const mapCategoriesTree = (rows: CategoryTreeDTO[]): CategoryTree[] => {
	// Map for Categories
	const categoryMap = new Map<string, CategoryTree>();
	const rootCategories: CategoryTree[] = [];
	// create all nodes
	rows.forEach((row) => {
		const category: CategoryTree = {
			id: row.id,
			name: row.name,			
			slug: row.slug,
			parentId: row.parent_id,
			orderHint: row.order_hint,
			depth: row.depth,
			rootId: row.root_id,
			rootName: row.root_name,
			rootSlug: row.root_slug,	
			children: [];
		};
		categoryMap.set(row.id, category);
	});
	// Hierarchical
	rows.forEach((row) => {
		const category = categoryMap.get(row.id);
		if (!category) return;
		if (row.parent_id && categoryMap.has(row.parent_id)) {
			// children category
			const parent = categoryMap.get(row.parent_id);
		if (parent) {
			parent.children.push(category);
		}
		} else {
			//root category
			rootCategories.push(category);
		}
	});
	return rootCategories
};

export const getCategoriesTree = async (): Promise<CategoryTree[]> => {
	const { data } = await supabase
	.rpc(RpcFunctions.getCategoriesTree)
	.throwOnError();
	return mapCategoriesTree(data ?? []);
};
```
**Сlient usage**
```
// TanStack Router
const { _splat } = Route.useParams();       // 'root/child' or 'slug'
const currentSlug = _splat.split('/').at(-1)!;

export const ROUTES = {
  // ...
  CATEGORY: '/category/$', 
  // ...
} as const;

`<Link>`  **`params={{ _splat: 'root/child/...' }}`**.

  const fullPath = useFullPath
    ? [pathPrefix, node.slug].filter(Boolean).join('/') // 'root/child' or 'slug'
    : node.slug;

```

#### `getCategoryBreadcrumbs(catId)`
**Signature**
```
async function getCategoryBreadcrumbs(catId: string): Promise<CategoryNode[]>
```
**Purpose**  
Fetch the **ancestor chain** for a category up to the root — suitable for rendering breadcrumbs on PDP/PLP pages.

**Data source**  
RPC `public.get_category_ancestors(cat_id)` (server-side recursive CTE). Exposed to anon/auth for read.

**Returned shape & ordering**
- `CategoryNode[]` with `id, name, slug, parent_id, depth`.
- The RPC includes `depth` values; if you need a strict root→…→current order, sort by `depth ASC` on the client before rendering (or use the array as returned if your RPC already orders that way).
**Implementation**
```
export const getCategoryBreadcrumbs = async (catId:string):Promise<CategoryNode[]> => {
	const { data } = await supabase
	.rpc('get_category_ancestors', {
		cat_id: catId,
	})
	.throwOnError();
	return mapCategoryBreadcrumbs(data ?? []);
}
export const getCategoryBySlug = async (slug: string): Promise<CategoryDTO | null> => {
	const { data } = await supabase
	.from('categories')
	.select('*')
	.eq('slug', slug)
	.maybeSingle()
	.throwOnError();
	return data ?? null;
};
```
**Сlient usage**
```
{ splat }: { splat: string }

const segments = splat.split('/').filter(Boolean);
const currentSlug = segments.at(-1) ?? '';
const { data: trail = [] } = useCategoryBreadcrumbs(currentSlug);

<nav aria-label="Breadcrumb">
	<ol>
		<li>
			<Link to={ROUTES.HOME}>Home</Link>
		</li>
		{trail.map((t, i) => {
			const href = segments.slice(0, i + 1).join('/');
			const isLast = i === trail.length - 1;
			return (
				<li key={t.id} aria-current={isLast ? 'page' : undefined}>
					{isLast ? (
						<span>{t.name}</span>
					) : (
						<Link
						to={ROUTES.CATEGORY}
						params={{ _splat: href }}
						preload="intent">						
						{t.name}
						</Link>
					)}
				</li>
			);
		})}
	</ol>
</nav>

```
