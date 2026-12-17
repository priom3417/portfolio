<!-- Copy to coding-standards.md. Stage S5 fills in the parts that depend on the technology; project-setup confirms them. -->
# Coding Standards

- Language: **English only** for code, comments, commits and docs. Only exception: text that users see in another UI language.
- Version control: Git. One feature/fix per branch.
- Database changes: always through <the framework's migrations>; <seeders> for reference/demo data; <factories> for test data.
- Testing: automated backend and frontend tests are required. See [testing-strategy.md](testing-strategy.md).
- API: keep API documentation up to date.
- Configuration: environment-based config; separate development and production environments.
- Secrets: never commit secrets. Use `.env` (gitignored) and secure credential management. See [security-privacy.md](../02-architecture/security-privacy.md).
- AI: call AI only through the AI service layer — never a provider SDK directly from business logic. See [ai-guidelines.md](../02-architecture/ai-guidelines.md).
- Feature access: check plan access through the dynamic feature-access system — never hard-code plan names. See [feature-access.md](../02-architecture/feature-access.md).
- UI text: in <place of the UI text files>, in every UI language. Never written directly in a screen. A test fails when a text is missing in one language.
- Style / formatting & linting: <tools, link the ADR>.
- Naming: use the terms in [glossary.md](../00-product/glossary.md). <Words the framework already uses, and what we use instead.>
- Error handling: see [below](#error-handling).
- Code structure: see [below](#code-structure).

## Code structure

<!-- Say where each kind of code goes. One short rule per line, with the folder. -->
- **Request handling:** <thin controllers; where input is validated>
- **Business logic:** <folder; one class, one job>
- **Outside services:** <folder; behind our own classes>
- **Access checks:** <where>
- **Fixed sets of values:** <e.g. enums>
- **What we do not use:** <patterns that are not wanted, e.g. a repository layer>

## Error handling

- Use the framework's own error handling. Do not build a separate system.
- **Never hide an error.** Handle it or log it.
- **Wrong input:** show the message next to its field, and keep what the user typed.
- **Unexpected error:** tell the user in simple words what did not work and what they can do now, in their UI language. Never show technical details.
- **No answer from the server** (e.g. no internet): show a message on the same screen and keep what the user typed.
- **Database changes that belong together:** use a transaction, so either all are saved or none.
- **Background jobs:** for a temporary problem, try <3> times in total, waiting longer each time. Then mark the job as failed, and tell the user if they are waiting for the result.
- **Payments:** never automatically retry anything that charges or refunds money.
- **Where errors go:** <server log, dashboard>. What may be logged: [security-privacy: Logs](../02-architecture/security-privacy.md#logs).
- **Alerts (from launch):** <who is told, how, and how often; no user data in the alert>
