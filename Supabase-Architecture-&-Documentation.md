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

## Ecommerce database diagram
https://dbdiagram.io/d/Ecommerce-database-\diagram-6899ccd51d75ee360a0679af
