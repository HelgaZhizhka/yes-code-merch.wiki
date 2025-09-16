## Categories helpers RPC functions

These helpers use the generated `Database` types (`supabase gen types typescript`) and your initialized Supabase client.
```
import { supabase } from '@/shared/api/supabaseClient';
import type { Database } from '@shared/api/database.types';

type Public = Database['public'];
export type Category = Public['Tables']['categories']['Row'];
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

## Categories: children, subtree, breadcrumbs
##### `getCategoryChildren(parentId)`

**Signature**
```
async function getCategoryChildren(parentId: string): Promise<Category[]>
```
**Purpose**  
Fetch **direct children (one level)** of a given category. Use it to render a sub-menu or to show tiles for the next level down.
**Data source**  
`public.categories` (client-readable under our RLS/grants).
**Query details**
- Filter: `parent_id = parentId`
- Order: `order_hint ASC, name ASC` (stable UX ordering)
**Returns**
- `Category[]` — an array of child rows, possibly empty.
**Implementation**
```
export async function getCategoryChildren(parentId: string) {
  const { data, error } = await supabase
    .from('categories')
    .select('*')
    .eq('parent_id', parentId)
    .order('order_hint', { ascending: true })
    .order('name', { ascending: true });
  if (error) throw error;
  return data as Category[];
}

```
**Example**
```
const children = await getCategoryChildren(categoryId);
return (
  <ul>
    {children.map(c => (
      <li key={c.id}><a href={`/c/${c.slug}`}>{c.name}</a></li>
    ))}
  </ul>
);
```
**Notes**
- If you need to list **all descendants**, use `getCategoryTree(rootId)` instead.
#### `getCategoryChildrenBySlug(slug, { limit = 20, offset = 0 })`
*Heads-up:** the current implementation in code is **paged** (defaults to 20). If you don’t want pagination, either pass a sufficiently large `limit` or replace this helper with a 2-step call: `getCategoryBySlug(slug)` → `getCategoryChildren(category.id)`.

**Signature**
```
async function getCategoryChildrenBySlug(
  slug: string,
  opts?: { limit?: number; offset?: number }
): Promise<Category[]>
```
**Purpose**  
Resolve a category by `slug`, then return its **direct children (one level)**.
**Data source**
- `public.categories` (first to find the category by slug), then again for children.
**Returns**
- `Category[]` — direct children of the matched category.
- Returns `[]` if no category exists for the slug
**Implementation**
```
export async function getCategoryChildrenBySlug(slug: string) {
  const cat = await getCategoryBySlug(slug);
  if (!cat) return [];
  return getCategoryChildren(cat.id);
}

```
**Examples**
```
// Quick: default 20 children (paged)
const kids = await getCategoryChildrenBySlug('men');

// No pagination: request many (temporary workaround)
const allKids = await getCategoryChildrenBySlug('men', { limit: 1000 });

```
**Recommendation (no pagination use-case)**  
Prefer:
```
const cat = await getCategoryBySlug('men');
const kids = cat ? await getCategoryChildren(cat.id) : [];

```
#### `getCategoryTree(rootId)`

**Signature**
```
export type CategoryNode = {
  id: string;
  name: string;
  slug: string;
  parent_id: string | null;
  depth: number; // 0 for root in the subtree; increments downward
};

async function getCategoryTree(rootId: string): Promise<CategoryNode[]>
```
**Purpose**  
Fetch a **full subtree** starting from `rootId` (root + all descendants at all depths). Ideal for building left-side navigation trees, filter trees, or sitemap structures.

**Data source**  
RPC `public.get_category_subtree(root_id)` (server-side recursive CTE). Exposed to anon/auth for read.

**Returned shape**
- `CategoryNode[]` with `id, name, slug, parent_id, depth`
    - `depth` is `0` for the root, increasing as you go down.
    - The function returns a **flat list**; build nesting on the client if needed.
**Implementation**
```
export async function getCategoryTree(rootId: string) {
  const { data, error } = await supabase.rpc('get_category_subtree', { root_id: rootId });
  if (error) throw error;
  return (data ?? []) as CategoryNode[];
}

```
**Typical client usage**
```
const nodes = await getCategoryTree(rootId);
const byParent = new Map<string|null, CategoryNode[]>();
nodes.forEach(n => {
  const arr = byParent.get(n.parent_id) ?? [];
  arr.push(n);
  byParent.set(n.parent_id, arr);
});

function render(parentId: string | null) {
  const list = byParent.get(parentId) ?? [];
  return (
    <ul>
      {list.map(n => (
        <li key={n.id}>
          <a href={`/c/${n.slug}`}>{n.name}</a>
          {render(n.id)}
        </li>
      ))}
    </ul>
  );
}


```
**Notes**
- For **just one level**, use `getCategoryChildren(parentId)` (cheaper).
- If you need only ancestors/breadcrumbs, use `getCategoryBreadcrumbs(catId)`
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
export async function getCategoryBreadcrumbs(catId: string) {
  const { data, error } = await supabase.rpc('get_category_ancestors', { cat_id: catId });
  if (error) throw error;
  return (data ?? []) as CategoryNode[];
}

```
**Examples**
```
const trail = await getCategoryBreadcrumbs(category.id);
// Обычно RPC уже отсортирован; если хочешь жёстко от корня к текущей:
const ordered = [...trail].sort((a, b) => a.depth - b.depth);

<nav aria-label="Breadcrumb">
  <ol>
    {ordered.map(c => (
      <li key={c.id}>
        <a href={`/c/${c.slug}`}>{c.name}</a>
      </li>
    ))}
  </ol>
</nav>

```
**Notes**
- `Breadcrumbs` is read-only and safe on anon key under our RLS setup.

- **Top (root) categories** → use `getRootCategories()` (these are rows with `parent_id IS NULL`).
    
- **One level under any category** (root or non-root) → use `getCategoryChildren(parentId)`. It returns only the **direct** children of that `parentId`.
    
- **All descendants at any depth** → use `getCategoryTree(rootId)` (recursive; heavier)