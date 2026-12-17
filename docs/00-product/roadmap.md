# Roadmap

Scope source: [overview.md §9](overview.md#9-release-scope). Each item is one feature, with one spec in [../01-features/](../01-features/README.md) and one plan in [../06-plans/](../06-plans/README.md) before coding.

- **Order:** build the features in number order. "Needs" lists the features that must be done first.
- **Name:** the name in `code` is the spec and plan file name, e.g. `/new-feature project-setup`.
- **Size:** S, M or L is an estimate of how complex the feature is. Split anything larger than L.
- **Admin Portal parts** are built with the feature they belong to.
- **Menu items, buttons and links** to a page are added by the feature that builds that page. Until then, a page built earlier may miss that call to action, and its spec names what is missing. Before the launch of the MVP, every public page has its call to action.
- Items only name the scope. The rules are in the linked overview sections.
- **Numbers** are permanent: a new feature gets the next free number, also if it is built earlier.
- **Going live:** the MVP goes live as a whole, after feature 20. After that, every feature goes live when it is done and merged, so `main` is always the same as the live site.
- **Changes:** a `Change:` line is a change to a feature that is done or whose spec is approved, found while another feature was built ("Change during the build" in [workflow.md](../04-guides/workflow.md)). Open lines are done before the next feature starts.

## Changes

_None._

## MVP (v0.1)

### Outside this repository

| Needed before | Result | Who |
|---|---|---|
| Feature 1 starts | A private GitHub repository, connected to this folder, with `main` pushed. Composer and Docker Desktop are installed ([ADR 0013](../03-decisions/0013-repository-development-and-testing.md)) | Product owner |
| Feature 12 starts | The budget ranges ([#5](open-questions.md)) and the points of the law ([#14](open-questions.md)) are decided | Product owner |
| Feature 19 starts | The domain name ([#2](open-questions.md)) and the Hetzner plan ([#10](open-questions.md)) are decided, the domain is bought, and there are accounts at Hetzner, Resend, Cloudflare and UptimeRobot | Product owner |
| Feature 20 starts | The case studies are chosen ([#3](open-questions.md)). Their texts and images, the profile texts, the photo, the CV and the text of the Privacy page are ready | Product owner |

### Foundations
- [ ] **1. Project setup** `project-setup` (M): Laravel and Next.js, database, Redis, API base, test and code style tools, CI, coding patterns, error handling, logs without personal data, local development. [Architecture](../02-architecture/overview.md). Needs: none
- [ ] **2. Admin login** `admin-login` (M): creation of the one Admin account, login with two-factor authentication, recovery codes, block after failed logins, password reset, automatic logout. [§5.10](overview.md#510-admin-portal). Needs: 1
- [ ] **3. Login security** `login-security` (M): change the login email, password and two-factor device, new recovery codes, the last 10 logins. [§5.10](overview.md#510-admin-portal). Needs: 2
- [ ] **4. Settings** `settings` (M): how code reads settings, the Settings page with the notification email address, and the behaviour of every Admin Portal form: warning for unsaved changes, and refusal of a save after a change in another tab. [§4](overview.md#language-and-notifications), [§5.10](overview.md#510-admin-portal). Needs: 2
- [ ] **5. Private file storage** `private-files` (S): upload of images and files, private storage, and sending only files that are public at that moment. [Architecture: File storage](../02-architecture/overview.md#file-storage). Needs: 2
- [ ] **6. Website shell** `website-shell` (M): visual design, layout, header, footer, light and dark mode, 404 page, title and description of every page, and the page refresh after a content change, with its warning and "Try again" button. [§4](overview.md#pages-of-the-public-website), [§5.10](overview.md#510-admin-portal). Needs: 2

### Projects
- [ ] **7. Projects** `projects` (L): projects as draft or published, Tech Tags, preview, cover image, order, featured mark, changed URLs, and the Projects page with its filters. [§5.2](overview.md#52-projects-and-case-studies). Needs: 4, 5, 6
- [ ] **8. Case studies** `case-studies` (M): the case study of a project in Markdown, screenshots, diagrams, and the Case Study page. [§5.2](overview.md#52-projects-and-case-studies). Needs: 7
- [ ] **9. Confidential projects** `confidential-projects` (M): Client Name and Other Client Names, hidden details on every page, API response and file, and the Client Name Check that all later public texts use. [§5.2](overview.md#52-projects-and-case-studies), [§5.10](overview.md#510-admin-portal). Needs: 8

### Profile and Career
- [ ] **10. Profile** `profile` (M): profile, photo, experience, education, skills and Skill Categories, the "Available for work" badge, the social links in the footer, and the About page. [§5.1](overview.md#51-profile-and-career). Needs: 4, 9
- [ ] **11. Resume and CV** `resume-cv` (S): Resume page, CV upload and download, and the count of CV downloads. [§5.1](overview.md#51-profile-and-career). Needs: 10

### Contact
- [ ] **12. Contact form** `contact-form` (L): Contact page, "Hire me" buttons, saving the message, budget ranges, protection against spam, notification to the Admin, auto-reply, and emails that could not be delivered. [§5.9](overview.md#59-contact). Needs: 4, 11
- [ ] **13. Inbox** `inbox` (M): list, filters and search, message status, mark for a failed email, deletion, "Spam", and the number of messages per month. [§5.9](overview.md#59-contact). Needs: 12

### Other pages and numbers
- [ ] **14. Home** `home` (S): Home page with the profile, featured skills and featured projects. [§4](overview.md#pages-of-the-public-website). Needs: 12
- [ ] **15. Privacy page** `privacy-page` (S): the page, and its text in the Admin Portal. [§4](overview.md#pages-of-the-public-website), [§5.10](overview.md#510-admin-portal). Needs: 12
- [ ] **16. Dashboard** `dashboard` (M): Umami and the visit numbers, incl. visits from the links in job applications, CV downloads, messages by subject, number of new messages, and the choice of the month. [§5.10](overview.md#510-admin-portal). Needs: 13
- [ ] **17. Search engine optimization** `seo` (S): share tags, sitemap, robots file and structured data. [§4](overview.md#quality-targets). Needs: 14, 15

### Launch
- [ ] **18. Backups and alerts** `backups-alerts` (M): daily encrypted backups, deletion after 30 days, restore, and email alerts for an error or a failed backup. [§4](overview.md#quality-targets). Needs: 4, 5, 16
- [ ] **19. Production deployment** `production-deployment` (L): server, Docker Compose, HTTPS, deployment from GitHub Actions, real emails, backups to Cloudflare R2, and the alert when the site is down. [ADR 0005](../03-decisions/0005-hosting-and-deployment.md). Needs: 3, 17, 18
- [ ] **20. Launch checks** `launch-checks` (M): the real content is checked, quality targets, full user flows, security, a tested restore, and removal of all test data and test numbers. [§4](overview.md#quality-targets), [§9](overview.md#9-release-scope). Needs: all features above

## Next (v0.2)

Each feature contains its sections on the Home page and its numbers on the Dashboard. Before a feature goes live, the [manual checks](../04-guides/testing-strategy.md#manual-checks) are done for its pages.

### Outside this repository

| Needed before | Result | Who |
|---|---|---|
| Feature 21 starts | A Cal.com account, the check of its free plan ([#11](open-questions.md)), and the days and hours for calls ([#7](open-questions.md)) | Product owner |
| Feature 25 starts | The people who give a testimonial are known ([#6](open-questions.md)) | Product owner |

### Features
- [ ] **21. Call booking** `call-booking` (M): "Book a call" buttons, the calendar on the Contact page after "Show calendar", and the number of bookings. [§5.6](overview.md#56-call-booking). Needs: 20
- [ ] **22. Products** `products` (M): Products page, link with a project, and the count of "Visit product" clicks. [§5.3](overview.md#53-products). Needs: 20
- [ ] **23. Services** `services` (M): Services page with services, work process and FAQ. [§5.4](overview.md#54-services-and-packages). Needs: 21
- [ ] **24. Packages** `packages` (M): packages with prices, and the package name in a booking or message. [§5.4](overview.md#54-services-and-packages). Needs: 23
- [ ] **25. Testimonials** `testimonials` (M): testimonials on the Services page and in case studies, with the permission of the person. [§5.5](overview.md#55-testimonials). Needs: 23
- [ ] **26. Checks of v0.2** `v02-launch-checks` (S): quality targets and full user flows of the whole site with all v0.2 features. [§4](overview.md#quality-targets). Needs: 21–25

## Later / ideas

Not scheduled, in this order. Split into numbered features after v0.2.

- Blog ([§5.7](overview.md#57-blog)), with scheduled publishing for posts and projects and the list of scheduled content on the Dashboard
- Newsletter ([§5.8](overview.md#58-newsletter)), with its subscriber numbers on the Dashboard
- The tool that finds, downloads and deletes all data of one visitor ([§5.10](overview.md#510-admin-portal)), together with the Newsletter
