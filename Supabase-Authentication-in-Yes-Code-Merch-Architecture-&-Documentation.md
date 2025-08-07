### Supabase Documentation

[[Supabase Docs](https://supabase.com/dashboard/project/tlnboeuoaezawexbrblg/api?page=users-management)](https://supabase.com/dashboard/project/tlnboeuoaezawexbrblg/api?page=users-management)
Supabase automatically documents all the data added to it. You can explore all tables, fields, and also see example queries.

This document details the complete authentication flow in the Yes Code Merch project, powered by Supabase. 

### Architecture

- __Supabase__ is used as the backend for authentication and user management.

- __TanStack Router__ is used for navigation, and TanStack Query for async state.

- __Viewer Store__ (`src/shared/viewer/model.ts`): Centralized state for user session, status, and error, persisted in local storage.

- __API Layer__ (`src/shared/api/auth/index.ts`): All authentication logic (login, registration, password reset, etc.) is encapsulated here, using the Supabase client.

- __Hooks__ (`src/shared/viewer/hooks.ts`): Provide React hooks for all auth flows, tightly integrated with the viewer store and react-query.

- __Guards__ (`src/shared/routing/auth-guard.ts`): Route-level access control based on viewer status.


## Supabase Client Initialization
- Located in `src/shared/api/supabase-client/index.ts`.
> **shared/api/supabase-client.ts**
> Initializes the Supabase client and sets up basic configuration.

> **shared/api/database.types.ts**
> Contains types auto-generated based on the Supabase schema.

- Uses `createClient<Database>(SUPABASE_URL, SUPABASE_ANON_KEY)` with strict typing.
- All API calls use this client instance.

## Session Management
- __Session State__: Stored in the viewer store (`useViewerStore`), which tracks:

  - `status`: initial, loading, authenticated, guest, error
  - `session`: Supabase session object or null
  - `error`: last error, if any

- __Persistence__: Store is persisted in local storage (`enablePersist: true`).

- __Initialization__: On app start, `useInitViewer`:

  - Loads the current session from Supabase (`getSession`)
  - Subscribes to session changes (`onAuthStateChange`)
  - Updates the viewer store accordingly

## Login Flow
- __Form__: Email and password (validated via zod).

- __API Call__: `login` (calls `supabase.auth.signInWithPassword`)

  - On success, session is stored in viewer store.
  - On error, error is shown via toast.

- __UI__: On success, redirect to home.

## Registration Flow
### Step 1: Sign Up

- __Form__: Email, password, confirm password (validated via zod).

- __API Call__: `signUp` (calls `supabase.auth.signUp`)

  - On success, user receives a confirmation email.
  - `emailRedirectTo` is set to onboarding step.
  - If user already exists, error is shown.
 
- __UI__: On success, redirect to registration success page.
- The user receives an email with a reference to the confirmation of registration. When you click on a link, it is redirected to the onboarding form. 

### Step 2: Onboarding (Profile Completion)

- __Multi-step form__: Profile info, shipping/billing address, etc.

- __API Call__: `completeRegistration` (calls Supabase RPC `complete_registration`)

  - All data is validated and sent to backend.
  - On success, user is redirected to home.

- __Validation__: Each step is validated via zod; final data is validated before submission.

## Password Reset Flow
### Step 1: Request Reset

- __Form__: Email (validated via zod).

- __API Call__: `resetPassword` (calls `supabase.auth.resetPasswordForEmail`)

  - On success, user is prompted to check email.
  - `redirectTo` is set to the reset password page.

### Step 2: Set New Password

- __Form__: New password, confirm password (validated via zod).

- __API Call__: `updateUser` (calls `supabase.auth.updateUser`)

  - On success, user is redirected to home.
  - On error, error is shown via toast.

## Logout Flow

- __API Call__: `logout` (calls `supabase.auth.signOut`)
- __State Update__: Clears session from viewer store and react-query cache.

## Authorization Checks

- __Viewer Status__: All protected routes use `authGuard` to check viewer status.

  - If `requireAuth` is true and user is not authenticated, redirect to login.
  - If `requireAuth` is false and user is authenticated, redirect to home/profile.

- __Hook__: `useAuthRedirect` can be used in components to enforce redirect logic.

## Error Handling

- All API calls catch and handle errors, updating the viewer store and showing user-friendly messages via toast.
- Errors are strictly typed and surfaced in the UI.

## Integration Patterns

- __Hooks__: All UI forms use custom hooks (`useLoginForm`, `useRegistrationForm`, `useFormStep`, etc.) that encapsulate API calls, validation, and navigation.
- __React Query__: Mutations are used for all async actions, with onSuccess/onError handlers.
- __Viewer Store__: Central point for session and status, used across the app for access control and personalization.

## Flow Diagrams

### Registration

1. User submits registration form → `signUp` → Supabase creates user, sends confirmation email.
2. User confirms email, redirected to onboarding.
3. User completes onboarding steps → `completeRegistration` → Supabase RPC stores profile data.

### Login

1. User submits login form → `login` → Supabase authenticates, returns session.
2. Session is stored in viewer store, user is redirected to home.

### Password Reset

1. User submits email → `resetPassword` → Supabase sends reset email.
2. User follows link, submits new password → `updateUser` → Supabase updates password

## Security Considerations

- All sensitive operations (registration, login, password reset) are handled via Supabase secure endpoints.
- Session tokens are managed by Supabase and never exposed to the frontend directly.
- All user data is validated both client-side (zod) and server-side (Supabase).
[Supabase Auth Docs](https://supabase.com/docs/guides/auth)
---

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

---

### `countries` Table

Stores a list of supported countries. The app currently uses a single region hardcoded in `shared/config`: `REGION = 'EU'`.

Each country includes:

* `iso_code` – two-letter code (e.g. 'ES')
* `name` – full country name (e.g. 'Spain')
* `region` – default is 'EU'

**How to fetch countries from the client:**

```ts
const { data: countries } = await supabase
  .from('countries')
  .select('iso_code, name')
  .eq('region', EU_REGION);
```
