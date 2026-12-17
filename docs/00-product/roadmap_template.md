<!-- Copy to roadmap.md. -->
# Roadmap

Scope source: [overview.md §9](overview.md#9-release-scope). Each item is one feature, with one spec in [../01-features/](../01-features/README.md) and one plan in [../06-plans/](../06-plans/README.md) before coding.

- **Order:** build the features in number order. "Needs" lists the features that must be done first.
- **Name:** the name in `code` is the spec and plan file name, e.g. `/new-feature project-setup`.
- **Size:** S, M or L is an estimate of how complex the feature is. Split anything larger than L.
- **Admin Portal parts** are built with the feature they belong to.
- Items only name the scope. The rules are in the linked overview sections.
- **Numbers** are permanent: a new feature gets the next free number, also if it is built earlier.
- **Changes:** a `Change:` line is a change to a feature that is done or whose spec is approved, found while another feature was built ("Change during the build" in [workflow.md](../04-guides/workflow.md)). Open lines are done before the next feature starts.

## Changes

<!-- Format: - [ ] **Change: <N>. <Feature name>** `change/<short-title>`: <what changes>. From: <feature that caused it> -->
_None._

## MVP (v0.1)

### Outside this repository
<!-- Work the product depends on but that is not a feature here: another system of ours, payment gateway approval, domain, business documents, lawyer, email provider approval. Delete if none. -->

| Needed before | Result | Who |
|---|---|---|
| Feature <N> starts | <what must be ready> | |

### Foundations
<!-- Common foundations are suggested here. Keep only what the overview needs; change the order and the text. -->
- [ ] **1. Project setup** `project-setup` (M): framework, database, test and code style tools, coding patterns, error handling, local development. Needs: none
- [ ] **2. UI base & app shells** `app-shells` (M): visual design, UI languages, layouts of each surface. [§4](overview.md#4-product-surfaces). Needs: 1
- [ ] **3. Authentication** `authentication` (M): sign-up, email verification, login, password reset, data isolation. [§3](overview.md#account-rules). Needs: 2
- [ ] **4. Admin Portal base** `admin-portal` (M): admin login, manage users. Needs: 3
- [ ] **5. Settings** `settings` (S): how code reads settings, and the admin page for them. Needs: 4
- [ ] **6. Plans & Feature Access** `plans-feature-access` (L): plans, limits, access check by feature key. [§6](overview.md#6-revenue-model). Needs: 4
- [ ] **7. Private file storage** `private-files` (S): private storage, access check, short-lived links. Needs: 3

### <Capability group>
- [ ] **8. <Feature name>** `<feature-name>` (<S|M|L>): <scope in one sentence>. [§5.1](overview.md#5-core-capabilities). Needs: <numbers>

### Billing & Landing Page
- [ ] **<N>. Payments** `payments` (L): checkout, payment verification, billing history. [§6](overview.md#6-revenue-model). Needs: 6
- [ ] **<N>. Subscriptions** `subscriptions` (L): buy, renew, expire, cancel, admin management. [§6](overview.md#6-revenue-model). Needs: <payments>
- [ ] **<N>. Landing Page** `landing-page` (M): home, pricing, legal pages, SEO. [§4](overview.md#4-product-surfaces). Needs: 2, 6

### Launch
- [ ] **<N>. Account deletion & data download** `account-data` (L). [§3](overview.md#account-rules). Needs: every feature above that stores user data
- [ ] **<N>. Production deployment** `production-deployment` (M): server, CI, encrypted backups, error alerts. Needs: <…>
- [ ] **<N>. Launch checks** `launch-checks` (M): load test, full user flows, security. Needs: all features above

## Next (v0.2)

## Later / ideas
- 
