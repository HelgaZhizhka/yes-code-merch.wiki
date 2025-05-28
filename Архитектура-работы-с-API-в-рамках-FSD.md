## Общая структура:
`API Layer → Service Layer → Model/Mapper → Store → View`

Соблюдаем поток данных строго сверху вниз. 

**Структура по FSD:**
```
src/
  shared/         ← общие модули (UI, lib, api, routing)
  entities/       ← бизнес-сущности (Product, User)
  features/       ← юзкейс-фичи (Auth, Cart, Search)
  widgets/        ← крупные блоки интерфейса (Header, Footer)
  pages/          ← страницы (маршруты)
  app/            ← настройка приложения (App)

```

Разделение по слоям внутри фичи (пример: features/auth)
```
features/
└── auth/
    ├── api/
    │   └── authApi.ts          ← низкоуровневые вызовы (axios / SDK)
    ├── services/
    │   └── authService.ts      ← бизнес-логика (login, register)
    ├── model/
    │   ├── store.ts            ← zustand store
    │   └── types.ts            ← типы Model
    ├── lib/
    │   └── mappers.ts          ← преобразование DTO → Model
    └── ui/
        └── LoginForm.tsx       ← визуальный компонент

```

**DTO → Mapper → Model**
```
[ DTO (данные с бэка) ]
        ↓
[ Mapper (lib/mappers.ts) ]
        ↓
[ Model (model/types.ts) ]

```

DTO (данные с бэка):
```
{
  "product_id": 123,
  "product_name": "Cool T-Shirt",
  "product_price": 29.99,
  "created_at": "2024-04-22T10:00:00Z"
}
```
Model (данные в приложении):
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
Чистота типов, единообразие, отказ от "магических строк" и грязных данных по всему проекту.

* Компоненты не знают об API
* Store не делает запросов — только Service
* Мапперы обязательны для всех внешних данных
* DTO не прокидываются в UI
* Низкоуровневые вызовы (через axiosInstance / fetch) находятся в shared/api/ и используются только внутри Service Layer.

Антипаттерны
* ❌ fetch из компонентов
* ❌ бизнес-логика в компоненте
* ❌ raw DTO в UI
* ❌ прямой доступ к API из Store
* ❌ отсутствие мапперов и типов

```
[ View (React) ]
        ↓
[ Store (Zustand) ]
        ↓
[ Service (features/.../services/) ]
        ↓
[ API (shared/api/http.ts или api/products.ts) ]
        ↓
[ axios / fetch ]
        ↓
[ Backend ]

```
