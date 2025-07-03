### Документация Supabase
[Supabase документация](https://supabase.com/dashboard/project/tlnboeuoaezawexbrblg/api?page=users-management)

Supabase самостоятельно документирует вседанные, которые в него добавляются. Здесь можно посмотреть не только какие таблицы и какие поля в них существуют, но также примеры запросов. 

**Взаимодействие с API находится в слое shared**

1. **Доменный сегмент - API функции и интерфейсы**

> **shared/api/supabase-client.ts**
> Содержит инициализацию клиента Supabase и базовые настройки. 

> **shared/api/database.types.ts**
> Содержит типы данных, сгенерированные на основе схемы Supabase. 
> **shared/api/auth**
> Содержит интерфейсы для аутентификации и данных пользователя:

> * LoginDTO - Данные для входа
> * SignUpDTO - Данные для регистрации
> * RegisterDTO - Расширенные данные для полной регистрации

> Предоставляет функции для работы с аутентификацией:
> * **login** – Вход пользователя через Supabase Auth
> * **logout** – Выход из системы
> * **signUp** – Базовая регистрация аккаунта
> * **createViewer** – Создание расширенного профиля через RPC (Remote Procedure Call, когда клиент может попросить сервер выполнить заранее созданную функцию (например, complete_registration), передавая ей параметры как при обычном вызове процедуры, но по сети). Об этой функции подробнее написано ниже. 
> * **register** – Комбинированный метод для полной регистрации (аккаунт + профиль)

> Содержит функции преобразования данных:

> **mapViewerDataToRpcArgs** - Преобразует данные пользователя в формат для RPC-вызовов

**2. Сегмент сессии**

> *  **shared/session/model.ts** – Хранит данные текущей сессии. Предоставляет селекторы для проверки авторизации. 
> *  **shared/session/lib/init-session.ts**  – метод управлени загрузкой сессии
> *  **shared/session/hooks.ts** – хук, который подписывается на получение сессии при инициализацию главного компонента App, и описывается при размонтировании

**3. Сегмент пользователя прилодения Viewer**

> **shared/viewer/hooks.ts** 
> Хуки React Query для операций с аутентификацией:
> * **useLogin** Хук для входа пользователя с обработкой состояний
> * **useLogout** Хук для выхода с очисткой кеша и состояния
> * **useRegister** Хук для регистрации пользователя
> * **useAuth** хук для получения состояния авторизации

**4. Компоненты для конкретных страниц**

**pages/login/hooks.ts**

Реализация хуков формы логина:
* **useLoginForm** Объединяет React Hook Form с мутацией логина

**pages/registration/hooks.ts**

Реализация хуков формы регистрации:
* **useRegistrationForm** Управляет данными формы и вызывает API

### Поток данных при работе с Supabase
**Инициализация сессии:**
При загрузке приложения проверяется наличие активной сессии. Состояние аутентификации помещается в глобальное хранилище Zustand

**Вход пользователя:**
* Форма логина собирает данные пользователя
* Хук **useLogin** вызывает функцию **login** из API-слоя
* Результат сохраняется в хранилище session

**Регистрация пользователя:**
* Форма регистрации собирает данные профиля. 
* Хук **useRegister** вызывает функцию **register**. 
* API-функция **register** выполняет два последовательных вызова: **signUp** для создания аккаунта через Supabase Auth и **createViewer** для сохранения дополнительных данных через RPC

**Выход пользователя:**
* Хук **useLogout** вызывает API-функцию **logout**
* Сессия очищается в хранилище состояния
* Кеш запросов сбрасывается

## Регистрация пользователя

Проходит в два этапа: **signUp** для создания аккаунта через Supabase Auth и **createViewer** для сохранения дополнительных данных через RPC функцию. 

### Что делает RPC-функция Supabase `complete_registration`

1. **Добавляет или обновляет** профиль пользователя в таблице `customers`.
2. **Создаёт один или два адреса** в таблице `addresses`:
    - как минимум — адрес доставки (`shipping`);
    - дополнительно — отдельный адрес оплаты (`billing`), если не указано, что `useShippingAsBilling = true`.

**Пример объекта RegisterDTO, который отправляется с формы регистрации:**

```
{
  email: 'test@example.com',
  password: 'password',
  firstName: 'Olga',
  lastName: 'Zh',
  phone: '123456789',
  title: 'Ms.',
  dateOfBirth: '1977-09-19',
  company: 'Yes Code',
  shippingAddresses: [
    {
      country: 'ES',
      city: 'Madrid',
      streetName: 'Calle Nueva',
      streetNumber: '12',
      postalCode: '100000',
      isDefault: true
    }
  ],
  useShippingAsBilling: true
}
```

На клиенте собираем все данные с формы в три этапа:

* 1 – email password
* 2 - firstName, lastName, phone, и  optional: title,  dateOfBirth, company 
* 3 – shippingAddresses
* 4 – useShippingAsBilling по умолчанию - true, если она false, то пользователю необходимо еще ввести billingAddresses с теми же полями, что и для shippingAddresses. 

Все эти данные собираются в три этапа, но отправляются один раз по кнопке Submit. 

###  Что делает RPC внутри

1. Вставляет/обновляет запись в `public.customers`

> В таблицу заносятся:
> - `first_name`, `last_name`, `title`, `phone`, `email`
> - дата рождения (`date_of_birth`) и компания (`company`)
> - `user_id` — автоматически берётся через `auth.uid()`

2. Добавляет адреса в public.addresses

> Адрес доставки (shipping)

> - Всегда создаётся
> - `is_shipping_address = true`
> - `is_default_shipping = shipping.isDefault`
> - Он может также быть и `billing`, если `useShippingAsBilling = true`

> Адрес оплаты (billing)

> - Добавляется только если `useShippingAsBilling = false`
> - `is_billing_address = true`
> - `is_default_billing = billing.isDefault`

> Если useShippingAsBilling = true и shipping-адрес дефолтный, то он автоматически помечается и как default billing

В запросе на клиенте используется мэеппер  **mapDataRegistrationFormToRpcArgs(viewer)**. Все данные из формы мапятся в нужные snake_case аргументы через функцию mapDataRegistrationFormToRpcArgs, затем отправляются как rpcArgs. 
Согласно паттерну, который описан ниже. 

### Общий архитектурный подход работы с данными API. 
### Data Transfer Object to Front-End Model Object
**DTO → Mapper → Model**
```
[ DTO ]
        ↓
[ Mapper (model/mappers.ts) ]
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

###  Таблица `countries` 

Содержит список стран, поддерживаемых на сайте. В проекте один регион, он занесен в константу shared/config – REGION = 'EU';

Каждая страна имеет:

- `iso_code` — двухсимвольный код (например, `'ES'`)
- `name` — название страны (например, `'Spain'`)
- `region` — регион (по умолчанию `'EU'`)

### Как получить список стран с клиента
```
const { data: countries } = await supabase
  .from('countries')
  .select('iso_code, name')
  .eq('region', EU_REGION);
```

### Валидация postal_code

Для валидации можем использовать RegExp по странам. [Список почтовых кодов стран](https://en.wikipedia.org/wiki/List_of_postal_codes)
Возможно есть библиотеки или пакеты для валидации. 