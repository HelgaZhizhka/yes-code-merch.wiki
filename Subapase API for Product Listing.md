### Product Listing (PLP / Search)
This guide explains how to fetch and render product lists on the storefront using our Supabase-powered RPC `**public.get_catalog**`. It covers routing, sorting, pagination, and price display (base vs discounted). All calls are safe from the browser with the anon key under our RLS/grants.
#### `getCatalog(params)`
- **Use** `**getCatalog(params)**` **for all storefront lists** (category PLP and search). It now returns:
    - `price` (base/master price),
    - `final_price` (discounted),
    - `master_variant_id` (for PDP routing/preselect),
    - `image_url`, `sku`, `stock`, `product_attrs`, etc.
- **Routing:** Link cards by **product** `**slug**` → `/p/:slug`. Optionally pass `?v=:master_variant_id`.
**Signature**
```
type GetCatalogParams = {
  inCategory?: string | null;      // category UUID (subtree filter)
  q?: string | null;               // case-insensitive search by product name
  sortBy?: 'final_price' | 'price' | 'name' | 'created_at';
  sortDir?: 'asc' | 'desc';
  page?: number;                   // 1-based
  pageSize?: number;               // default 24
};

async function getCatalog (params: GetCatalogParams): Promise<CatalogItem[]>
```
**Returns**
```
type CatalogItem = {
  product_id: string;
  slug: string;
  name: string;
  price: number;             // base/master price
  final_price: number;       // discounted (may equal base if no discount)
  currency: string;          // ISO 4217 code (char(3))
  sku: string;               // master SKU
  stock: number;
  image_url: string | null;  // primary image (variant-level)
  product_attrs: Record<string, unknown>; // aggregated product-level attributes
  created_at: string;        // ISO
  master_variant_id: string; // for PDP variant preselect or URL query
};
```
**Behavior**
- Filters by full **subcategory tree** when `inCategory` is provided.
- Text search by name via `q` (case-insensitive).
- Sorting is **whitelisted** (safe): `'final_price' | 'price' | 'name' | 'created_at'`.
- Pagination is page-based: `page` (≥ 1) × `pageSize`.
- Only **published** products are returned (enforced by server-side policies).
```
export const getCatalog = async({
  inCategory = null,
  q = null,
  sortBy = 'created_at',
  sortDir = 'desc',
  page = 1,
  pageSize = 24,
}: GetCatalogParams) => {
  const { data, error } = await supabase.rpc('get_catalog', {
    in_category: inCategory, q, sort_by: sortBy, sort_dir: sortDir, page, page_size: pageSize,
  });
  if (error) throw error;
  return (data ?? []) as CatalogItem[];
}
```
### Common scenarios
#### 1) Category PLP
```
const items = await getCatalog({
  inCategory: categoryId,
  sortBy: 'created_at',
  sortDir: 'desc',
  page: 1,
  pageSize: 24,
});
```
#### 2) Search page
```
const items = await getCatalog({
  inCategory: null,
  q: searchTerm,
  sortBy: 'name',
  sortDir: 'asc',
  page: 1,
  pageSize: 24,
});
```
#### 3) Homepage — first root category by default
```
const roots = await getRootCategories();
const firstRoot = roots?.[0]?.id ?? null;
const items = await getCatalog({ inCategory: firstRoot, page: 1, pageSize: 24 });
```
#### 4) "Deals" — sort by discounted price
```
const items = await getCatalog({
  inCategory: categoryId,
  sortBy: 'final_price',
  sortDir: 'asc',
  page: 1,
  pageSize: 24,
});
```
#### ### 5) Infinite scroll / Load More (page-based)
```
const nextPage = page + 1;
const more = await getCatalog({ inCategory: currentCategoryId, page: nextPage, pageSize: 24 });
```
### Rendering product cards

**Price display logic**
```
const showDiscount = item.final_price < item.price;
const displayedPrice = showDiscount ? item.final_price : item.price;
```
**Link to PDP (SEO-friendly)**
```
<Link href={`/p/${item.slug}?v=${item.master_variant_id}`}>{item.name}</Link>
```
(Or omit `?v=...` and select the master variant by default on PDP.)
```
// 
<Link href={`/p/${item.slug}?v=${item.master_variant_id}`}>
  <a>
    <img src={item.image_url ?? '/placeholder.jpg'} alt={item.name} />
    <h3>{item.name}</h3>
    {item.final_price < item.price ? (
      <>
        <s>{item.price.toFixed(2)} {item.currency}</s>
        <strong>{item.final_price.toFixed(2)} {item.currency}</strong>
      </>
    ) : (
      <strong>{item.price.toFixed(2)} {item.currency}</strong>
    )}
  </a>
</Link>

```

**Recommended card fields**
- Image: `image_url`
- Title: `name`
- Price: `final_price` (with strikethrough of `price` when discounted)
- Badges/specs: derive from `product_attrs` (e.g., material, gender, season)
#### Notes & best practices
- `page` must be ≥ 1; treat empty arrays as “no results”.
- Keep `pageSize` reasonable (e.g., 24–48). Very large sizes reduce performance.
- If you need **total counts** for pagination UI, add a companion RPC (e.g., `get_catalog_count(...)`) or build a combined RPC that returns `{ items, total }`.
- Caching/ISR: safe to cache per `(inCategory, q, sortBy, sortDir, page, pageSize)` tuple.
- Security: the RPC enforces subtree filtering and whitelisted sorting on the server; it’s safe to expose in the browser.