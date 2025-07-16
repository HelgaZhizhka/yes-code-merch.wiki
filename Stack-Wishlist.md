## Technology Choices 
For this project was selected a tech stack that combines modern practices, high performance, scalability, and developer-friendly tools. 
Here's a breakdown of the technologies used and the reasoning behind each choice:
1. Start project bundler - [TanStack](https://tanstack.com/) + [pnpm](https://pnpm.io/motivation)
TanStack is a type-safe framework combining powerful tools like Router 7, Query, and SSR, enabling performant applications with minimal boilerplate. pnpm is significantly faster and more space-efficient than npm/yarn. TanStack Code routing. 
2. Typing – TypeScript. 
3. CSS Modules. 
4. State Management – [Zustand](https://zustand.docs.pmnd.rs/getting-started/introduction) Lightweight, fast, no boilerplate. Hooks-first and ideal for small to mid-sized apps.
5. API & Backend – 
   *  1 - [Supabase](https://supabase.com/) Powerful Backend-as-a-Service: comes with authentication, database, real-time subscriptions, and storage out of the box. Easy to set up and customize for project needs.
   * 2 - Backend full Stack
   * 3 - Commercetools SDK with [commercetools-project-sync](https://github.com/commercetools/commercetools-project-sync) for updating

6. Styling – [Tailwind CSS](https://tailwindcss.com/) Utility-first, responsive, and scalable. Enables rapid UI development directly in JSX.
7. UI Components - [shadcn/ui](https://ui.shadcn.com/) Modern UI built on top of Radix UI. Lightweight, customizable, and avoids unnecessary abstraction.
8. Form Validation – [React Hook Form ](https://ui.shadcn.com/docs/components/form), [React 19 Form](https://mattburgess.medium.com/react-hook-form-vs-react-19-1e28009e6557), [Zod](https://zod.dev/) deeply with TypeScript, offering powerful type inference and a clean, declarative API.
9. Code Quality | ESLint + Prettier + Husky + lint-staged + stylelint – Git hooks and auto-formatting ensure consistent code quality and style.
10. Testing – [Vitest](https://vitest.dev/guide/)  + [Playwriting](https://playwright.dev/) Vitest is fast and intuitive for unit tests. Playwright is selected for end-to-end testing due to its multi-browser support, debugging tools, and screenshot capabilities. 

### 🔗 Useful Links
* [pnpm – Motivation & Benefits](https://pnpm.io/motivation)
* [Tailwind Workshop](https://tailwind-workshop.vercel.app/)
* [CSS Modules](https://github.com/css-modules/css-modules)
* [Supabase documentation](https://supabase.com/docs)
* [React Hook Form vs React 19](https://mattburgess.medium.com/react-hook-form-vs-react-19-1e28009e6557)
* [TanStack Router](https://habr.com/ru/articles/871528/)
* [TanStack React Query](https://dev.to/pedrotech/tanstack-react-query-crash-course-4ggp)
* [React Query](https://www.youtube.com/watch?v=_3eyfF_iJMY)
* [Zustand & React query](https://youtu.be/Egg8jH0Yj14?si=QnrT_7iqKW8ta1pZ)
* [Tailwindcss](https://tailwindcss.com/)
* [Tailwindcss Play](https://play.tailwindcss.com/cgJYCp8LoL?layout=preview)
* [Ttailwind Course](https://tailwind-workshop.vercel.app/introduction)
* [Zod 4](https://zod.dev/v4)

## Planned Features
* Dark/Light theme toggle
* Service Worker support
* OAuth authentication
* Content Security Policy (CSP)
* Protection against XSS (Cross-Site Scripting) attacks
* HTTPS with SSL certificates
* Docker containerization
* Full order checkout and payment flow ? [Simulate payments to test your integration.](https://docs.stripe.com/testing)


(Deployment considerations and comparison will be added later)






















