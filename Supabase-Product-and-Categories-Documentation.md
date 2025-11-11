# E‑commerce Product and Categories Architecture

**Based on the Commercetools model, adapted for Supabase.**
In the catalog, every product entity is linked to a **Product Type**.
A product type is a template that defines the **set of possible attributes** a product may have.
This gives flexibility: you can create different product types with tailored sets of properties.
**Examples**
- Type “T‑Shirt” — attributes: color, size, material.
- Type “Laptop” — attributes: CPU, RAM, display.
Attributes come in two scopes:
- **Product‑level** (shared by all variants, e.g., brand, material)
- **Variant‑level** (differ per variant, e.g., color, size)
---
## 2. Product Data Model (high‑level, without field tables)
Below are the core entities we use in Supabase. Full field lists are in the DB diagram linked at the end.
### 2.1 `product_types` — Product Types
A catalog of product templates (e.g., T‑Shirt, Mug). A product type determines which attributes are available to products of that type.
### 2.2 `attribute_definitions` — Attribute Schema per Type
For each product type we define the available attributes: system name, label for UI, data type (text/number/enum/date/boolean), whether it’s required, and **scope** via `is_variant_attribute`:
- `true` → the attribute is stored on **variants** (e.g., color, size)
- `false` → the attribute is stored on the **product** (e.g., brand, material)
### 2.3 `products` — Product Card
### 2.4 `product_variants` — Variants (SKU)
Concrete sellable units (e.g., T‑Shirt “black / M”). Store SKU, base price (before catalog discounts), currency, stock, and a flag `is_master` for the **master variant** (exactly one per product by convention).
### 2.5 `product_variant_attributes` — Variant Attribute Values
For each variant, store values for attributes where `is_variant_attribute = true` (e.g., color, size). Values are JSON so we can represent text, number, boolean, date or enum safely.
### 2.6 `product_attributes` — Product‑level Attribute Values
For attributes where `is_variant_attribute = false` (e.g., brand, material), store values on the product itself (JSON).
### 2.7 `product_images` — Images per Variant
Images are attached to **variants**, so different colors can have different galleries. Mark one image as `is_primary` per variant; use `sort_order` for gallery ordering.
- **PLP (list)**: show the **primary image of the master variant** (or the first by `sort_order`).
- **PDP (detail)**: show all images for the currently selected variant (order by `is_primary DESC, sort_order ASC`).
---
## 3. Product Flow & Usage
### 3.1 Create Type & Attributes
1. Insert a row into `product_types` (e.g., “T‑Shirt”).
2. Define attributes in `attribute_definitions` with proper `type` and `is_variant_attribute` flags (e.g., `color` & `size` as variant attributes; `brand` & `material` as product attributes).
### 3.2 Create Product & Variants
1. Create a row in `products` linked to the product type.
2. Create **one or more** rows in `product_variants`; mark exactly one `is_master = true`.
3. Set attribute **values**:
- product‑level values → `product_attributes`
- variant‑level values → `product_variant_attributes`
1. Attach images to each variant in `product_images` and mark the primary image.
### 3.3 Display in Catalog (PLP) & PDP (Product Listing Page & Product Detail Page)
- Query `products` where `is_published = true`.
- Join the **master variant** to get price/SKU/stock.
- Join the primary image of the master variant.
- If needed, fetch product attributes (brand/material) and variant attributes (color/size of the selected variant).
---
## 4. Categories
Categories form a tree using a self‑reference (`parent_id`). A product can belong to multiple categories through a many‑to‑many link.
### Client rules (recommended)
- **Header menu:** fetch **root categories** (`parent_id IS NULL`).
- **Category page:** list child categories for any depth (use an RPC like `get_category_subtree(category_id)`).
- **Breadcrumbs:** build the chain from root to current (use an RPC like `get_category_ancestors(category_id)`).
---
## 5. Discounts & Coupons
We separate two independent mechanisms:
1) **Catalog (Product) Discounts** — automatic, change the **final variant price** before the cart (analog of `discounted` in Commercetools).
2) **Coupons** — a promo code entered in the cart; applied on top of any catalog discounts.
### 5.1 Catalog Discounts (`product_discounts`)
- Scope: entire **product** (all its variants) or a **single variant**.
- Types:
- `percent` — reduce by a percent of the base price.
- `amount` — subtract a fixed amount (EUR).
- Validity window: `valid_from` / `valid_to` (either may be NULL).
- Selection rule: for a given variant, pick **one** active discount with the **highest `priority`**; if tied, the most recently updated.
**Final price calculation (per variant):**
- If `percent` → `final = round(base * (1 - value/100), 2)`
- If `amount` → `final = max(0, base - value)`
- If none → `final = base`
**Display:**
- Show `original_price` (struck‑through) and `final_price` (active).
- When adding to cart, snapshot both original and final unit prices into `cart_items`
### 5.2 Coupons (`coupons`)
- Scope:
- `cart` — apply to the whole cart subtotal.
- `product` — apply only to targeted product/variant line items.
- Types: `percent` (0..100) or `amount` (EUR).
- Constraints: `valid_from`/`valid_to`, `min_order_total`, global and per‑user redemption limits.
- One coupon per order (to keep UX and math simple).
- Applied **on top of** catalog discounts (i.e., to already discounted variant prices).
**Application algorithm (cart time):**
1. Validate `is_active`, date window, `min_order_total`, redemption limits.
2. Determine scope: entire cart or only matching line items by `target_product_id`/`target_variant_id`.
3. Compute discount (percent or amount) but never let totals go negative.
4. Store `coupon_code` and computed `coupon_discount` on the cart; copy to the order at checkout; increment `used_count`.
---
## 6. Implementation Notes
- Store images in **Supabase Storage** and use **Image Transform** parameters (`width`, `height`, `resize`, `quality`, `format`) for responsive images.
- Use RLS to protect user‑owned data (carts, orders, addresses). Catalog tables should be read‑only for public, write by admin/service role.
- Prefer **RPCs** for complex reads (PLP, category trees, breadcrumbs, pricing).
- Pagination: use `page` + `page_size` (LIMIT/OFFSET) initially; switch to cursor‑based if needed for scale.
- Sorting: whitelist fields in RPC (e.g., `price`, `name`, `created_at`) and sanitize direction.
---
**Database Diagram (DBML):** https://dbdiagram.io/d/Ecommerce-database-diagram-6899ccd51d75ee360a0679af
