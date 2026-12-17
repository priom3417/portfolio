# Coding Standards

- Language: **English only** for code, comments, commits, docs and UI text.
- Version control: Git. One feature/fix per branch.
- Database changes: always through Laravel migrations; seeders for start values and demo data; factories for test data. What each one may contain: [testing-strategy: Test data](testing-strategy.md#test-data).
- Testing: automated backend and frontend tests are required. See [testing-strategy.md](testing-strategy.md).
- API: follow [api-conventions.md](../02-architecture/api-conventions.md), and keep the API documentation up to date.
- Configuration: environment-based config; separate development and production environments. In Laravel, read `env()` only inside the `config/` files.
- Settings: values that the Admin can change are read only through the one settings service. See [settings-registry.md](../02-architecture/settings-registry.md).
- Secrets: never commit secrets. Use `.env` (gitignored) and secure credential management. See [security-privacy.md](../02-architecture/security-privacy.md).
- Confidential work: never write the real client name of a Confidential Project in code, tests, docs or commit messages. ([ADR 0013](../03-decisions/0013-repository-development-and-testing.md#consequences))
- UI text: fixed interface text is written directly in the component or screen. There are no translation files, because the site is permanently in English only. Everything else is content from the Admin Portal ([overview §5.10](../00-product/overview.md#510-admin-portal)).
- Style / formatting & linting: Pint and Larastan (level 6) for the backend; Prettier, ESLint and TypeScript for the website ([ADR 0013](../03-decisions/0013-repository-development-and-testing.md)).
- Naming: use the terms in [glossary.md](../00-product/glossary.md). See [below](#naming).
- Error handling: see [below](#error-handling).
- Code structure: see [below](#code-structure).

## Naming

| Word in the framework | In this project |
|---|---|
| `User` model, `users` table | `Admin` model, `admins` table. There is no "User" in this product |
| "Service" for a class with business logic, `app/Services` | Not used, because a Service is something the owner offers to clients. Business logic is an Action; code for an outside service is in `app/Integrations`. The settings service is the class `Settings` |

## Code structure

### Backend (`backend/`)

- **Request handling:** thin controllers in `app/Http/Controllers`. Input is validated in Form Requests in `app/Http/Requests`.
- **API responses:** only through API Resources in `app/Http/Resources`, which list every public field by name. Never return a model directly.
- **Business logic:** `app/Actions`. One class, one job.
- **Admin Portal:** `app/Filament`. It saves, publishes and deletes through the same Actions as the rest of the application, so that no product rule, such as the Client Name Check, can be skipped.
- **Outside services** (Resend, Umami, Cal.com, page refresh in Next.js): `app/Integrations`, behind our own classes. Emails go through Laravel's mail layer.
- **Access checks:** the API token and the webhook signatures in middleware; the login of the Admin Portal in Filament. What is public is decided in one place per model, e.g. a query scope, never again in each controller.
- **Fixed sets of values:** PHP enums in `app/Enums`, e.g. Skill Level.
- **What we do not use:** a repository layer, `app/Services`.

### Public Website (`frontend/`)

- **Pages:** `app/` (Next.js App Router). Server Components by default. A Client Component only where the browser is needed, e.g. a form or the light/dark switch.
- **Components:** `components/`; the shadcn/ui components in `components/ui/`.
- **Calls to Laravel:** only through one API client in `lib/api/`, which runs only on the server. The browser never calls the API.
- **Business rules:** none. Laravel decides what is public and checks all input. The browser does only simple checks, e.g. an empty required field.
- **What we do not use:** database access, and `any` in TypeScript.

## Error handling

- Use the error handling of Laravel, Filament and Next.js. Do not build a separate system.
- **Never hide an error.** Handle it or log it.
- **Wrong input:** show the message next to its field, and keep what the person typed.
- **Unexpected error:** say in simple words what did not work and what the person can do now. Never show technical details.
- **No answer from the server** (e.g. no internet): show a message on the same screen and keep what the person typed.
- **Numbers from an outside service that cannot be loaded:** show "Not available", never zero. ([overview §5.10](../00-product/overview.md#510-admin-portal))
- **Database changes that belong together:** use a transaction, so either all are saved or none.
- **Background jobs:** safe to run twice. They are put in the queue only after the database change is saved. Only a temporary problem is tried again:

  | Job | Attempts in total | Waiting time between attempts | After the last failed attempt |
  |---|---|---|---|
  | Email | 4 | 1, 10 and 60 minutes | The job is marked as failed. For a Contact Message, the Inbox shows a mark ([overview §5.9](../00-product/overview.md#59-contact)) |
  | Page refresh of the Public Website | 3 | 10 and 30 seconds | The Admin sees a warning and a "Try again" button ([overview §5.10](../00-product/overview.md#510-admin-portal)) |

  A new kind of job gets its row here with the plan that adds it.
- **Where errors go:** the server log. Errors of Next.js are reported to Laravel. What may be logged: [security-privacy: Logs](../02-architecture/security-privacy.md#logs-and-ip-addresses).
- **Alerts (from launch):** an email to the Admin, with no personal data. How often the same error sends an email is decided in the feature spec ([ADR 0011](../03-decisions/0011-error-and-uptime-alerts.md)).
