## Feature-Sliced Design (FSD)
This project follows the Feature-Sliced Design (FSD) methodology to improve scalability, maintainability, and team collaboration.

### Why use FSD?
* 🔍 Clear structure: Every layer and segment has a clear responsibility
* ♻️ Reusability: Business logic and UI are separated into modular units
* 🚀 Scalability: The structure is easy to scale as the project grows
* 👥 Team-friendly: Each developer can work within isolated slices with minimal conflicts

### FSD allows us to:
* 🤝 Build scalable login/registration/profile flows
* 📦 Isolate entities like user, product, etc.
* 🔄 Combine SSR and client-side rendering
* 🔧 Reuse UI across different parts of the app

### What FSD covers:
* Application and UI architecture
* Clear layer separation: pages / features / entities / widgets / shared
* Isolated state and API logic
* Component- and feature-based modularity
FSD is framework-agnostic, but fits well with React and TanStack’s code-based routing approach.

[Example FSD Structure](https://github.com/HelgaZhizhka/yes-code-merch/blob/develop/docs/architecture.md)

**Additional resources:**
* Official FSD Docs: [feature-sliced.design](https://feature-sliced.github.io/documentation/ru/)
* [Feature-Sliced Design: The Ideal Frontend Architecture](https://medium.com/%40dtgasparyan/feature-sliced-design-the-ideal-frontend-architecture-84d701ad44ba)
* [ Архитектура современных FRONTEND приложений.  Преимущества и недостатки FSD](https://www.youtube.com/watch?v=c3JGBdxfYcU)

If you're unsure where to place your logic — ask before coding. 
It's easier to align early than fix later 

## Common API Architecture Pattern

**DTO → Mapper → Model**

```ts
[ DTO ]
     ↓
[ Mapper (model/mappers.ts) ]
     ↓
[ Model (model/types.ts) ]
```

**Example DTO:**

```ts
{
  "product_id": 123,
  "product_name": "Cool T-Shirt",
  "product_price": 29.99,
  "created_at": "2024-04-22T10:00:00Z"
}
```

**Mapped Model:**

```ts
interface Product {
  id: number;
  title: string;
  price: number;
  createdAt: Date;
}
```

**Mapper Function:**

```ts
export const mapDtoToProduct = (dto: ProductDto): Product => ({
  id: dto.product_id,
  title: dto.product_name,
  price: dto.product_price,
  createdAt: new Date(dto.created_at),
});
```
