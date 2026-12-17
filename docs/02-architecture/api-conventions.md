# API Conventions

The JSON API of Laravel, used by the Public Website ([ADR 0001](../03-decisions/0001-separate-website-and-backend.md)). The Admin Portal does not use it ([ADR 0002](../03-decisions/0002-admin-portal-and-login.md)).

- **Who uses the API:** only our own Next.js server. The visitor's browser never calls it: the contact form goes to Next.js, and Next.js sends it to Laravel.
- **Style:** REST with JSON.
- **Naming:** paths are plural nouns in `kebab-case`, e.g. `/api/v1/contact-messages`. Field names are in `snake_case`, with the code names of the [glossary](../00-product/glossary.md).
- **Auth:** every request has a secret token in the `Authorization` header. The token is in `.env` of both applications and never reaches the browser. A request without a valid token gets 401.
- **Hidden data:** a response contains only fields that may be public. Hidden fields of a Confidential Project, drafts and hidden entries are left out by Laravel, never by Next.js ([ADR 0001](../03-decisions/0001-separate-website-and-backend.md#consequences)). Something that is not public gets 404, the same as something that does not exist.
- **Error format:** the standard format of Laravel. `errors` is only there for invalid fields (422):

  ```json
  {
    "message": "The email field must be a valid email address.",
    "errors": {
      "email": ["The email field must be a valid email address."]
    }
  }
  ```

  Error messages never contain personal data, database errors or file paths.
- **Pagination:** the standard page format of Laravel, only for lists that have pages.
- **Versioning:** the version is in the path: `/api/v1`. Both applications are in one repository, so a change of the API and of the website is one commit. A new version is needed only if an old one must keep working.
- **Limits:** there is no general limit, because only our own website calls the API. The sending limit of the contact form is in [overview §5.9](../00-product/overview.md#59-contact). For it, Next.js sends the visitor's IP address with the request. Laravel accepts that address only with a valid token, and keeps it as described in [security-privacy.md](security-privacy.md#logs-and-ip-addresses).
- **Dates and time zones:** ISO 8601 in UTC, e.g. `2026-12-17T09:30:00Z`. A date without a time is `2026-12-17`.
- **Documentation:** a description of every endpoint, updated in the same change as the endpoint. The tool is not decided yet ([#15](../00-product/open-questions.md)).

## Addresses outside the API

These do not use the API token:

| Address | Called by | Protection |
|---|---|---|
| Images and the CV | The visitor's browser | Laravel sends only files that are public at that moment ([ADR 0006](../03-decisions/0006-file-storage.md)) |
| Webhooks from Resend and Cal.com (v0.2) | The external service | The signature of every request is checked |
| Page refresh in Next.js | Laravel | A separate secret token |
