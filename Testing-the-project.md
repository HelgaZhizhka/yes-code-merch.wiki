## Storybook 
Storybook is used for developing and documenting UI components in isolation. Visual documentation with live examples and controls

Use Storybook for:

* Reusable UI elements: Button, Input, Select, Modal, etc.
* UI components with multiple states: loading, error, success, etc.
* Composite components: Card, Badge, Category

Not needed for:

*  Full pages or layouts
*  Business logic

## Vitest
Vitest is used for unit testing logic-heavy parts of the application. These tests are fast, isolated, and easy to maintain.

Use Vitest for:

* Utility functions
* validation
* Custom hooks
* Pure business logic

Avoid:

* Repeating what’s already covered in Storybook or E2E

## Playwright – End-to-End Testing (E2E)
Playwright is used to simulate real user behavior across the entire app, including routing, API calls, and form interactions.

Use Playwright for:

* Authentication flows (login, logout, register)
* Checkout process or multi-step forms
* Validation behavior and interactive UI flows

Avoid:

* Verifying every individual component state — this is covered in Storybook

This layered approach ensures that:

Components are visually verified and documented (Storybook)

Logic is unit-tested (Vitest)

Real-world scenarios are validated (Playwright)

### Example testing Registration Page
Storybook - for visual coverage of UI components

Vitest - for unit/logic tests (e.g., validations, state)

Playwright - for e2e script: user passes all form steps

