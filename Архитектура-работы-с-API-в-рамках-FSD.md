# Data Transfer Object to Front-End Model Object
**DTO → Mapper → Model**
```
[ DTO (данные с бэка) ]
        ↓
[ Mapper (lib/mappers.ts) ]
        ↓
[ Model (model/types.ts) ]

```

DTO:
```
{
  "product_id": 123,
  "product_name": "Cool T-Shirt",
  "product_price": 29.99,
  "created_at": "2024-04-22T10:00:00Z"
}
```
Model:
```
interface Product {
  id: number;
  title: string;
  price: number;
  createdAt: Date;
}
```
Mapper:
```
export const mapDtoToProduct = (dto: ProductDto): Product => ({
  id: dto.product_id,
  title: dto.product_name,
  price: dto.product_price,
  createdAt: new Date(dto.created_at),
});

```
Purity of types, uniformity, rejection of "magic lines" and dirty data throughout the project.