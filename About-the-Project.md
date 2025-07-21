## Technologies and Project Architecture
Basic project requirements [RS eCommerce Application requirements](https://github.com/rolling-scopes-school/tasks/tree/master/tasks/eCommerce-Application).

The project is built using a modern technology stack that ensures scalability, SSR support, testability, and developer convenience:
*  **TanStack** — a collection of high-quality open-source utilities for web development. It provides headless, type-safe tools for routing, state management, data visualization, tables, and more. Ideal for building flexible and scalable web apps.
*  **FSD** (Feature-Sliced Design) — an architectural approach that structures code around business features and domain contexts, improving readability and maintainability.
* **pnpm** — a fast and efficient package manager.
* **TypeScript** — for strong typing and improved code safety during development.
* **React 19** (including useForm and action-based forms) + Zod for form validation and simplified form handling.
* **Tailwind CSS** + **shadcn/ui** — for fast and responsive UI styling, with full customization support.
* **Zustand** — a lightweight, minimalistic state management library.
* **Husky, lint-staged, ESLint, and Prettier** — used to ensure code quality, consistent formatting, and automated Git hooks.
* **Vitest** and **Playwright** — tools for unit and end-to-end testing.
* **Supabase** will serve as the backend: authentication, product database, shopping cart, user profiles. ?
* Netlify is the current choice for deployment. ? 

## Core Functionality
The project includes all the essential pages and features needed for a complete online store:
* Login and Registration pages 🖥️
* Main page 🏠
* Catalog page 📋
* Detailed Product page 🔎
* User Profile page 👤
* Basket page 🛒
* About Us page 🙋‍♂️🙋‍♀️

## Planned Extra Features (beyond the original scope)
We're planning to implement a number of additional features to enhance user experience and improve technical performance:
🔧 **Technical Enhancements:**
*  ✅ SSR
*  ✅ Playwright - end-to-end testing.
*  ✅ CSP (Content Security Policy) — to improve protection against XSS attacks.
*  ✅ SSL certificates — to ensure encrypted traffic and HTTPS support.
*  Magic link authentication — allowing authentification with [Magic Link](https://supabase.com/docs/guides/auth/auth-email-passwordless#with-magic-link)
*  Dockerized setup — for smoother local development and deployment.

🌈 **User Experience:**
* ✅ Dark/Light theme toggle — for personalized appearance.
* Service Workers — to support offline mode nd caching of assets.
* Multi languages

**Back-end:**
* Multi valutes
* Implement full order checkout and payment processing - test tools ?






