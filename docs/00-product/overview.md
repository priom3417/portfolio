---
doc: product-overview
version: 1.1
status: approved
updated: 2026-12-17
owner: Priom Bhowmik (product owner)
---

# Priom Bhowmik Portfolio — Product Overview

> The single source of truth for **what** Priom Bhowmik Portfolio is and **why**. Technical details live in [../02-architecture/](../02-architecture/overview.md); feature details live in [../01-features/](../01-features/README.md).

| | |
|---|---|
| **Product** | Priom Bhowmik Portfolio |
| **Type** | Personal portfolio website with an admin panel for its content |
| **Model** | No revenue model. The site brings in job offers and freelance clients; client work and payment happen outside the site |
| **Users** | Recruiters and hiring managers, freelance clients, the tech community and potential product users |
| **Country / market** | Global, mainly US/EU remote jobs and clients |
| **Currency** | USD (package prices are for display only) |
| **UI languages** | English only (default: English) |
| **Tagline** | Senior Backend Engineer — Laravel, APIs & SaaS |

---

## 1. Core concept — never lose this

Every feature, design and technical decision must respect these points. If a request conflicts with them, stop and ask the product owner.

1. **A portfolio, not a SaaS.** The site presents Priom Bhowmik's work to employers, clients and readers. It has no visitor accounts and takes no payments.
2. **All content is controlled by the admin.** Content can be changed from the Admin Portal at any time, without a code deployment. The only exception is fixed interface text (see §5.10).
3. **Every page has a clear call to action.** A visitor always knows the next step.
4. **English only.** The site has no other language.
5. **Confidential work stays confidential.** For work under an NDA, the client's name and screenshots must never be published.
6. **One admin only.** There are no other roles, and the admin login is protected with two-factor authentication.
7. **Visitor privacy.** Only privacy-friendly tracking is used, so no cookie banner is needed.

---

## 2. Problem

There is no single place that shows Priom Bhowmik's experience, projects, services, products and writing together. Visitors have little time, and they cannot quickly find proof of skill or a way to get in touch.

- Information is spread over several places.
- Existing profiles cannot show case studies in depth.
- The owner does not control the layout or the calls to action.

### How people solve it today

| Need | Current tool |
|---|---|
| Show experience and skills | CV PDF, LinkedIn |
| Show code | GitHub |

These tools are not enough for the reasons above. Priom Bhowmik Portfolio puts everything in one place, with detailed case studies and a clear next step for each visitor.

---

## 3. Target users

### Primary user groups

In order of priority. If the needs of two groups conflict, the higher group wins.

| Group | Who | Key needs |
|---|---|---|
| 1. Recruiters and hiring managers | International, hiring for remote jobs | See the stack, experience, time zone and CV within 30 seconds |
| 2. Freelance clients | Startups, agencies, small businesses | See the services, the cost and proof of work |
| 3. Tech community and potential product users | Readers and people interested in the owner's products | Read deep technical articles, discover the products |

### Secondary audience

None.

### Account rules

- **Who can sign up:** Nobody. Visitors have no accounts and there is no sign-up page. The single admin account is created once, during setup.
- **Account structure:** One admin account only.
- **Roles:** Admin only, with full control of the content.
- **Login:** Admin only: email and password, plus two-factor authentication.
- **Email verification:** Not needed for the admin account.
- **Age or country limits:** None.
- **Account deletion, and a copy or correction of their data:** The admin account cannot be deleted. Visitors can ask for a copy, a correction or the deletion of their data (contact messages, subscriber email, call bookings), and the admin does it. After deletion, nothing is kept, except anonymous numbers (no name or email), existing backups until they expire, copies of sent emails at the email service until they expire (at most 30 days), and a short note of the deletion request for 30 days. The admin also deletes, by hand, the emails of that visitor in their own mailbox, and asks the email service to delete its copies early.

---

## 4. Product surfaces

| Surface | Audience | Purpose |
|---|---|---|
| **Public Website** | Public: recruiters, freelance clients, readers | Present the owner's profile, projects, products, services and writing, and lead each visitor to a clear next step (contact, book a call, download the CV, visit a product, subscribe) |
| **Admin Portal** | The single admin only | Manage all content, read contact messages, and see the key numbers |

There is no User Portal, because visitors have no accounts.

**Platform:** Responsive website, designed mobile-first, with light and dark mode (the default follows the visitor's system setting). There is no mobile app. The Admin Portal is designed mainly for desktop, but reading messages and making small edits must also work on a phone.

### Pages of the Public Website

| Page | What it shows |
|---|---|
| **Home** | A short version of the other pages: name, headline, short bio, photo, time zone, main buttons, featured skills, projects, products, services and testimonials, and the latest blog posts |
| **About** | The owner's story, photo, experience, education, skills by category, and the CV download |
| **Projects** | The list of projects, with filters (§5.2) |
| **Case Study** | One page per case study (§5.2) |
| **Products** | The owner's own products (§5.3) |
| **Services** | Services, work process, packages, testimonials, FAQ and "Book a call" (§5.4, §5.5) |
| **Blog** | The list of posts, and one page per post (§5.7) |
| **Contact** | Contact form, contact details and the booking calendar (§5.6, §5.9) |
| **Resume** | The CV as a web page, and the CV download (§5.1) |
| **Privacy** | Which visitor data the site stores and why, and how a visitor can ask for a copy, a correction or the deletion of it (§5.10). Its call to action is a button to the Contact page |

Every page has a header with the menu, and a footer with the social links, the link to the Privacy page and, once it is released, the newsletter box. The "Available for work" badge is shown when it is on (§5.1). An address that does not exist shows the 404 page, with buttons to the Home and Projects pages. Which page comes in which release: §9.

### Language and notifications

**Language:** English only, on the Public Website, in the Admin Portal and in all emails.

**Notifications:** Email only. No SMS, push or chat-app messages.

| Recipient | Emails |
|---|---|
| Admin | New contact message; new, cancelled or rescheduled call booking; alert when the site is down, an error occurs or a backup fails; login blocked after failed attempts; password reset link; link to confirm a new login email |
| Visitor | Auto-reply to a contact message; call booking confirmation, cancellation or reschedule; reminder 24 hours before a call; request to confirm a newsletter subscription |
| Confirmed subscribers only | Newsletter |

- The admin gets no email for a new subscriber. The number of subscribers is shown in the Admin Portal.
- The admin can change the email address that receives the admin notifications from the Admin Portal. There are three exceptions. The alert that the site is down: it comes from an external monitoring service, because a site that is down cannot send emails, and its address is changed in that service. Call booking emails: their address is changed in the booking service. Login emails: the password reset link and the "login blocked" email always go to the login email address, and the link to confirm a new login email goes to the new address. There are no on/off switches for single notifications.

### Quality targets

| Topic | Target |
|---|---|
| Speed (Public Website) | Lighthouse score of 90 or more in every category, and the main content visible (LCP) in less than 2.5 seconds |
| Accessibility (Public Website) | WCAG 2.1 level AA |
| Basic search engine optimization | Title, description and share tags on every page, a sitemap, a robots file, and structured data |
| Backups | Every day: the database and the uploaded files. Each backup is kept for 30 days |

The speed and accessibility targets do not apply to the Admin Portal.

---

## 5. Core capabilities

### 5.1 Profile and Career

Visitors see who the owner is, their skills and work history, and whether they are available, and can download the CV. Recruiters, the first-priority group, must find this within 30 seconds.

#### How it works

1. The admin fills in the profile, experience, education and skills, and uploads the CV as a PDF.
2. The content appears on the Home, About and Resume pages.
3. The visitor reads it, downloads the CV, or presses "Hire me".
4. "Hire me" opens the Contact page with the subject "Job" already selected.

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| Education | A separate list: institution, degree, period | Yes (entries) |
| Resume page | Built automatically from Profile, Experience, Education and Skills | No (only its content) |
| CV file | One CV at a time. PDF only, maximum 5 MB. The admin makes the PDF, and keeps it in line with the Resume page | Yes (the file); the limits are fixed |
| Replacing the CV | The old file is deleted; the download link stays the same | No |
| Skill level | Shown as one word: Expert, Advanced or Familiar. No percentages or bars | Yes (per skill); the three words are fixed |
| Skill categories | At the start: Backend, Database, DevOps, Frontend, Tools | Yes (add, rename, delete) |
| Order of experience and skills | Set by dragging | Yes |
| "Available for work" badge | Shown when on, completely hidden when off. "Hire me" and "Book a call" work in both cases | Yes (on/off) |
| CV download count | Every download counts, also repeated downloads by the same person. Only the date, time and source page are stored; no IP address or name | No |
| Required fields | Profile: name, headline, email, time zone. Experience: company, role, start date. Education: institution, degree. Skill: name, category, level. Everything else is optional and is not shown when empty | No |
| Optional fields | Profile: short bio (Home page), story (About page), photo, LinkedIn, GitHub, city and country. Experience: location, key achievements, end date. Education: period | Yes (the content) |
| Current job | An experience without an end date shows "Present". More than one current job is allowed | Yes (per entry) |
| Publishing | Changes to the profile, experience, education and skills go live as soon as they are saved. There are no drafts for them | No |
| Contact details on the Resume page | Email, LinkedIn, GitHub, city and country. Never the phone number or full address | Yes (the details); which ones are shown is fixed |
| Skills on the Home page | Only the skills marked as featured, maximum 12 | Yes (which skills); the maximum is fixed |
| Profile photo | One optional photo, shown on the Home and About pages | Yes |
| Time zone text | Free text written by the admin, e.g. "UTC+6, overlaps with US/EU hours" | Yes |
| Client name check | Profile, experience, education and skills cannot be saved while their texts contain the client name of a confidential project. The text inside the CV file is not checked; the admin checks it | No |

#### Unusual cases

- **No CV uploaded:** the download button is hidden.
- **Wrong file type or too large:** the admin sees an error, and the current CV stays in place.
- **Deleting a skill category that still has skills:** not allowed; the admin must move or delete the skills first.
- **Required field empty, or end date before start date:** the entry is not saved, and the admin sees an error.
- **Featuring more than 12 skills:** not allowed; the admin sees an error.
- **Empty section** (e.g. no education added): the whole section is hidden, with its title. A skill category without skills is hidden too.
- **Deleting an experience, education entry or skill:** the admin must confirm first. The deletion is permanent and cannot be undone.

### 5.2 Projects and Case Studies

Visitors see proof of the owner's work: a list of projects, and detailed case studies of how the problems were solved.

#### How it works

1. The admin creates a project as a draft, fills it in, and can add a case study to it.
2. The admin checks the preview, and publishes the project immediately or schedules it.
3. The project appears as a card on the Projects page: thumbnail, title, one-line description and tech tags. Featured projects also appear on the Home page.
4. The visitor filters the projects by type and by tech.
5. The visitor opens a case study: problem, my role, solution (with architecture and challenges), results, screenshots and stack. A project without a case study has only its card, with the live or repository link if there is one.

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| Project type | Client, SaaS or Open source. Exactly one per project | Yes (per project); the three types are fixed |
| Tech tags | A list managed by the admin | Yes (add, rename, delete) |
| Case study | Optional for every project | Yes (per project) |
| Required to publish | Title, type, one-line description, cover image (not for a confidential project) and at least one tech tag. With a case study, also: problem, role, solution and results. Numbers in the results are optional | No |
| Required for a draft | Title only | No |
| Preview | Shows an unpublished project exactly as it will look on the site. Only the logged-in admin can open it | No |
| Writing format of a case study | Markdown | No |
| Confidential project | Client name, cover image, screenshots, live link and repository link are hidden. The card shows a generic image and the label "Confidential" | Yes (per project) |
| Client name | A separate field that only the admin sees. Required for a confidential project, also for a draft. It is the client for whom the work was done, not the owner's employer | Yes |
| Other names of the client | Optional. Short forms or other spellings, e.g. "Acme" for "Acme Ltd". Only the admin sees them, and the client name check looks for them too | Yes (per project) |
| Client name check | A confidential project cannot be published while the client name appears in any of its texts, in the descriptions (alt text) of its images or in its URL. How names are compared: §5.10 | No |
| Own SaaS products | Can be in both Projects (how it was built) and Products (what it does), with links between the two | Yes |
| Featured projects on the Home page | Maximum 3 | Yes (which projects); the maximum is fixed |
| Order on the Projects page | Set by dragging | Yes |
| Changed URL | The old link leads to the new one. For a confidential project, the old link shows the 404 page | No |
| Diagrams | Uploaded as images, maximum 5 per project. They are counted separately from the screenshots | Yes (the images); the maximum is fixed |
| Diagrams in a confidential project | Allowed. Before publishing, the admin must tick a box to confirm that nothing in the diagrams and texts identifies the client | No |
| Scheduled publishing | Uses the admin's time zone (UTC+6). The schedule can be changed or cancelled until the project is published | Yes (per project) |
| Editing a published project | Changes go live as soon as they are saved. There is no separate draft of the changes | No |
| Images | JPG, PNG or WebP, maximum 5 MB each. Maximum 10 screenshots per project. Every cover image, screenshot and diagram needs a description (alt text) | Yes (the images); the limits are fixed |
| Filters | One type and one tech at the same time; a project must match both. A type or tag without a published project is not offered | No |

#### Unusual cases

- **Client name found in a confidential project:** the project is not published, and the admin sees an error.
- **Making a project confidential without a client name, or emptying the client name of a confidential project:** the change is not saved, and the admin sees an error.
- **Changing the client name or the other names of a confidential project:** the client name check runs again. If a name is found in public text, the change is not saved, and the admin sees an error.
- **Making a published project confidential:** the client name check runs again. If the name is found, the change is not saved, and the admin sees an error. Once saved, the hidden details disappear from the site immediately, and direct links to the hidden images stop working.
- **Scheduling with an empty required field, or for a time in the past:** not allowed; the admin sees an error.
- **Emptying a required field of a published project:** the change is not saved, and the admin sees an error.
- **Wrong image type or too large:** the admin sees an error, and the current image stays in place.
- **An image without a description:** the admin sees an error, and the image is not added.
- **No project matches the filters:** the page shows "No projects found" and a button to clear the filters.
- **No published projects at all:** the Projects page shows a short message and a link to the Contact page.
- **Featuring a 4th project:** not allowed; the admin sees an error.
- **Fewer than 3 featured projects:** only those are shown. With none, the section on the Home page is hidden.
- **Deleting a tech tag that a project uses:** not allowed.
- **Unpublishing a project:** it becomes a draft again, and visitors see the 404 page. A featured project also stops being featured, so its place becomes free.
- **Deleting a project:** the admin must confirm first. The deletion is permanent and cannot be undone. For a confidential project, the client name is deleted too, and the confirmation warns that the client name check will no longer look for it.

### 5.3 Products

Visitors discover the owner's own SaaS products: what each one does, its status, and a link to it.

#### How it works

1. The admin adds a product. It starts as hidden.
2. The admin fills it in and makes it visible.
3. The product appears as a card on the Products page: logo, name, tagline, description and status. Featured products also appear on the Home page.
4. The visitor presses "Visit product" and goes to the product's own website.

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| Product page | Products are shown only as cards on the Products page. A product has no page of its own | No |
| Status | Live, Beta or Building. Exactly one per product. There is no status for a discontinued product; the admin hides or deletes it | Yes (per product); the three statuses are fixed |
| "Visit product" button | Live and Beta: the product link is required and the button is shown. Building: the link is optional; without a link, "Coming soon" is shown instead of the button | Yes (the link) |
| Required to make visible | Name, tagline, description and status, and the link for Live and Beta | No |
| Logo | Optional, one per product. JPG, PNG or WebP, maximum 5 MB. Without a logo, the first letter of the name is shown. There are no screenshots | Yes (the logo); the limits are fixed |
| Visibility | Visible or Hidden. A new product starts as Hidden. There is no scheduled publishing | Yes (per product) |
| Editing a visible product | Changes go live as soon as they are saved | No |
| Featured products on the Home page | Maximum 2 | Yes (which products); the maximum is fixed |
| Order on the Products page | Set by dragging | Yes |
| "Visit product" click count | Every click counts. Only the date, time, product and source page are stored; no IP address or name | No |
| Where "Visit product" opens | In a new tab | No |
| Link with a project | Optional, maximum one project per product. The card shows "Read the case study" only when the project is published and has a case study. The project links back only when the product is visible | Yes (per product) |
| Confidential projects | Cannot be linked with a product | No |
| Client name check | A product cannot be visible while its texts contain the client name of a confidential project | No |
| Required to save a hidden product | Name only. The status starts as Building | No |

#### Unusual cases

- **Making a product visible with an empty required field, or changing it to Live or Beta without a link:** the change is not saved, and the admin sees an error.
- **Emptying a required field of a visible product:** the change is not saved, and the admin sees an error.
- **Making a linked project confidential:** not allowed until the admin removes the link with the product; the admin sees an error.
- **No visible products:** the Products page shows a short message and a link to the Projects page.
- **No featured products:** the section on the Home page is hidden.
- **Featuring a 3rd product:** not allowed; the admin sees an error.
- **Hiding a featured product:** it also stops being featured, so its place becomes free.
- **Wrong logo type or too large, or a link that is not a valid web address:** the admin sees an error, and the current logo or link stays in place.
- **The product's own website is down:** the portfolio does not check this. The admin hides the product if needed.
- **Deleting a product:** the admin must confirm first. The deletion is permanent, cannot be undone, and includes the click count. A linked project stays; only the link is removed.

### 5.4 Services and Packages

Freelance clients see what the owner offers, how the work goes and what it costs, and take the next step. Prices are for display only; no payment is taken on the site.

#### How it works

1. The admin adds services, packages, work process steps and FAQ entries.
2. The admin makes the services and packages visible.
3. They appear on the Services page: services, work process, packages with prices, FAQ and "Book a call". Featured services also appear on the Home page.
4. The visitor presses "Book a call" on a package and goes to the call booking, or presses "Send a message", which opens the Contact page with the subject "Freelance" already selected.

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| Service page | All services are shown on the Services page. A service has no page of its own | No |
| Packages | One set for the whole site, not connected to a service | Yes (the packages) |
| Price | Always shown as "From $X", in USD, whole numbers only. Without a price, "Let's talk" is shown | Yes (per package) |
| Price unit | Per project, per month or per hour. One per package | Yes (per package); the three units are fixed |
| Number of visible packages | Maximum 3 | Yes (which packages); the maximum is fixed |
| Highlighted package | Maximum 1, with the label "Recommended" | Yes (which package); the maximum and the label are fixed |
| Package buttons | "Book a call" and a smaller "Send a message" link, with or without a price | No |
| Work process and FAQ | Two lists: add, edit, delete, and order by dragging. Changes go live as soon as they are saved | Yes |
| Visibility of services and packages | Visible or Hidden. A new one starts as Hidden. There is no scheduled publishing | Yes (per entry) |
| Featured services on the Home page | Maximum 3 | Yes (which services); the maximum is fixed |
| Order of services and packages | Set by dragging. The highlighted package keeps its place and only looks different | Yes |
| Required to save as hidden | Service: title. Package: name | No |
| Required to make visible | Service: title, description and at least one deliverable. Package: name and at least one feature, and the unit if there is a price | No |
| Required for a work process step or FAQ entry | Step: title and short description. FAQ entry: question and answer | No |
| Service icon | Optional, chosen from a ready-made list. Without a choice, a general icon is shown. No file upload | Yes (per service); the list is fixed |
| Editing a visible service or package | Changes go live as soon as they are saved | No |
| Package name in a booking or message | When the visitor comes from a package, its name is sent with the booking or message, and the visitor can see it. The name stays as it was at that time, even if the package is later changed or deleted | No |
| Client name check | A service or package cannot be visible, and a work process step or FAQ entry cannot be saved, while its texts contain the client name of a confidential project | No |

#### Unusual cases

- **Making a service or package visible with an empty required field, or emptying a required field of a visible one:** the change is not saved, and the admin sees an error.
- **Price below 1 or not a whole number:** the change is not saved, and the admin sees an error.
- **Showing a 4th package, featuring a 4th service or highlighting a 2nd package:** not allowed; the admin sees an error and must remove one first.
- **Hiding a featured service or the highlighted package:** it also stops being featured or highlighted, so its place becomes free.
- **No visible packages, no work process steps or no FAQ entries:** that section is hidden.
- **No featured services:** the section on the Home page is hidden.
- **No visible services:** a short message and a link to the Contact page are shown in place of the list.
- **Deleting a service, package, step or FAQ entry:** the admin must confirm first. The deletion is permanent and cannot be undone.

### 5.5 Testimonials

Visitors, mainly freelance clients, see what people who worked with the owner say about the work.

#### How it works

1. A client or colleague gives their opinion to the owner outside the site, e.g. by email or on LinkedIn.
2. The admin adds it as a testimonial. It starts as hidden.
3. The admin confirms that the person gave permission, and makes it visible.
4. It appears on the Services page. Featured testimonials also appear on the Home page, and a testimonial linked with a project also appears in its case study.

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| Who adds testimonials | Only the admin. Visitors cannot send one through the site | No |
| Where they are shown | Services page: all visible ones. Home page: only the featured ones. Case study: the ones linked with that project. Testimonials have no page of their own | No |
| Featured testimonials on the Home page | Maximum 3. There is no maximum on the Services page | Yes (which testimonials); the maximum is fixed |
| Order | Set by dragging | Yes |
| Permission | Before making a testimonial visible, the admin must tick a box to confirm that the person allowed their name, photo and words to be published. If the person later withdraws the permission, the admin deletes the testimonial | No |
| Required to save as hidden | Name only | No |
| Required to make visible | Name, role, testimonial text and the permission box. Company and photo are optional | No |
| Photo | Optional. JPG, PNG or WebP, maximum 5 MB. Without a photo, the first letter of the name is shown | Yes (the photo); the limits are fixed |
| Length of the text | Maximum 500 characters | No |
| Editing the person's words | Shortening and correcting spelling are allowed. The meaning must not be changed | No |
| Testimonial in another language | Translated into English by the admin and shown with the label "Translated" | Yes (per testimonial) |
| Link with a project | Optional, maximum one project per testimonial. A project can have several testimonials. The testimonial shows "Read the case study" only when the project is published and has a case study | Yes (per testimonial) |
| Confidential projects | Cannot be linked with a testimonial | No |
| Client name check | A testimonial cannot be visible while its name, role, company or text contains the client name of a confidential project | No |
| LinkedIn link | Optional, so that visitors can check that the person is real. Opens in a new tab | Yes (per testimonial) |
| Rating and date | Not shown. There are no star ratings | No |
| Visibility | Visible or Hidden. A new testimonial starts as Hidden. There is no scheduled publishing | Yes (per testimonial) |
| Editing a visible testimonial | Changes go live as soon as they are saved | No |

#### Unusual cases

- **Making a linked project confidential:** not allowed until the admin removes the link with the testimonial; the admin sees an error.
- **Client name of a confidential project found in a testimonial:** the testimonial is not made visible, and the admin sees an error.
- **Making a project confidential while a visible testimonial contains its client name:** not allowed; the admin sees an error.
- **No visible testimonials:** the section on the Services page is hidden.
- **No featured testimonials:** the section on the Home page is hidden. With none linked to a project, that part of the case study is hidden.
- **Featuring a 4th testimonial:** not allowed; the admin sees an error.
- **Text longer than 500 characters, or a link that is not a valid web address:** the change is not saved, and the admin sees an error.
- **Making a testimonial visible with an empty required field, or emptying a required field or removing the permission tick of a visible one:** the change is not saved, and the admin sees an error.
- **Wrong photo type or too large:** the admin sees an error, and the current photo stays in place.
- **Hiding a featured testimonial:** it also stops being featured, so its place becomes free.
- **Deleting a testimonial:** the admin must confirm first. The deletion is permanent, includes the photo, and cannot be undone.
- **Deleting a linked project:** the testimonial stays; only the link is removed.

### 5.6 Call Booking

Visitors, mainly freelance clients, choose a free time and book a call with the owner without leaving the site.

#### How it works

1. The visitor presses "Book a call" anywhere on the site and goes to the booking calendar on the Contact page.
2. The visitor presses "Show calendar", and the calendar loads.
3. The visitor chooses a free time and enters their name, email and subject, and optionally a note.
4. The booking is confirmed immediately. The visitor and the admin get an email, with the meeting link.
5. The visitor gets a reminder email 24 hours before the call.
6. The visitor can cancel or reschedule from the link in the email.

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| Who runs the calendar | An external booking service, shown inside the site. It handles the free times, the bookings, the meeting link and the booking emails | Yes (in the booking service, not in the Admin Portal) |
| Call type | One type only: a free 30-minute video call | Yes (in the booking service) |
| Place of the calendar | Only on the Contact page. Every "Book a call" button leads there | No |
| Loading the calendar | It never loads by itself, only after the visitor presses "Show calendar". A short text next to the button says that it is an external service. This keeps the site free of a cookie banner | No |
| Time zone | Times are shown in the visitor's own time zone, detected automatically. The visitor can change it | No |
| Booking form | Required: name, email and subject (Job, Freelance or Other). Optional: a short note | No |
| Package name | When the visitor comes from a package, its name is sent with the booking, and the visitor can see it (see §5.4) | No |
| Days and hours for calls | Deferred | Yes (in the booking service) |
| Earliest booking | At least 24 hours before the call | Yes (in the booking service) |
| Latest booking | Maximum 30 days ahead | Yes (in the booking service) |
| Break between calls | 15 minutes | Yes (in the booking service) |
| Calls per day | Maximum 3 | Yes (in the booking service) |
| Confirmation | Immediate, without approval by the admin | No |
| Cancel or reschedule | The visitor can do it until the call starts, from the link in the email. The admin can do it at any time | No |
| Reminder | One email to the visitor, 24 hours before the call | No |
| Several bookings by the same person | Allowed, without a separate limit. The admin cancels bookings that look like spam | No |
| Bookings in the Admin Portal | Only numbers: bookings per month, by subject. Names, emails and notes are kept only in the booking service | No |
| How bookings are counted | Each new booking counts once, in the month it was made. Rescheduling does not count again. A cancelled booking stays in the total, and the number of cancelled bookings is shown next to it | No |
| "Available for work" badge is off | Booking still works (see §5.1) | No |

#### Unusual cases

- **No free times:** a short message is shown, asking the visitor to use the contact form on the same page.
- **The admin is on holiday:** the admin blocks those days in the booking service. If no free times are left, the visitor sees the same message.
- **The calendar does not load:** a short message is shown, with a direct link to the booking page of the service and a request to use the contact form.
- **The visitor does not come to the call:** the site does nothing. The visitor can book again.
- **A visitor asks for the deletion of their booking data:** the admin deletes it in the booking service. The numbers in the Admin Portal stay, because they contain no name or email.

### 5.7 Blog

Visitors, mainly the tech community, read technical articles by the owner. The articles show the owner's knowledge and build the personal brand.

#### How it works

1. The admin writes a post in Markdown, with a preview. It starts as a draft.
2. The admin publishes it immediately or schedules it.
3. The post appears on the Blog page, newest first. The latest 3 posts also appear on the Home page.
4. The visitor finds posts by category, tag or search.
5. The visitor reads the post, with highlighted code blocks and the reading time.

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| Writing format | Markdown with a preview. Code blocks have syntax highlighting | No |
| Category | Exactly one per post, from a list managed by the admin | Yes (add, rename, delete) |
| Tags | 0 to 5 per post, from a list managed by the admin. Separate from the tech tags of projects | Yes (add, rename, delete); the maximum is fixed |
| Required to publish | Title, excerpt, body and category. Cover image and tags are optional | No |
| Required for a draft | Title only | No |
| Scheduled publishing | Uses the admin's time zone (UTC+6). The schedule can be changed or cancelled until the post is published | Yes (per post) |
| Editing a published post | Changes go live as soon as they are saved. There is no separate draft of the changes | No |
| Changed URL | The old link leads to the new one | No |
| Dates | The publish date is always shown. "Updated on" is shown only when the admin ticks it after a big change | Yes (per post) |
| Search | In the title, excerpt, body and tags | No |
| Filters | One category, one tag and a search at the same time; a post must match all of them | No |
| Order on the Blog page | Newest first, 10 posts per page. Posts cannot be pinned or featured | No |
| Posts on the Home page | Always the latest 3 | No |
| Comments | None | No |
| Reading time | Calculated automatically from the length of the text, shown in minutes, e.g. "5 min read" | No |
| Related posts | Chosen automatically, maximum 3: first the posts with the most tags in common, then the newest posts of the same category | No |
| Images | JPG, PNG or WebP, maximum 5 MB each, maximum 20 per post. Every image inside the text needs a description (alt text). Without a cover image, the card shows only text | Yes (the images); the limits are fixed |
| Share image | Always made automatically, with the post title and the owner's name. It changes when the title changes. No own image can be uploaded | No |
| RSS feed | The latest 20 posts: title, excerpt and link, not the full text | No |
| Client name check | A post cannot be published while its texts, tags or URL contain the client name of a confidential project | No |
| End of a post | Newsletter box, related posts and a "Copy link" button. No social media share buttons and no likes | No |

#### Unusual cases

- **Deleting a category or tag that a post uses:** not allowed.
- **Client name of a confidential project found in a post:** the post is not published, and the admin sees an error. The same check runs when a published post is edited (the change is not saved) and when a post is scheduled (the schedule is not saved).
- **Making a project confidential while a published or scheduled post contains its client name:** not allowed until the admin corrects the post; the admin sees an error.
- **No published posts:** the Blog page shows a short message and a link to the Projects page. The section on the Home page is hidden.
- **Fewer than 3 published posts:** the Home page shows only those.
- **No post matches the search or filters:** the page shows "No posts found" and a button to clear the filters.
- **Category or tag without a published post:** it is not shown to visitors.
- **No related posts:** that part of the post is hidden.
- **Scheduling with an empty required field, or for a time in the past:** not allowed; the admin sees an error.
- **Emptying a required field of a published post:** the change is not saved, and the admin sees an error.
- **Wrong image type or too large:** the admin sees an error, and the current image stays in place.
- **Unpublishing a post:** it becomes a draft again, and visitors see the 404 page.
- **Deleting a post:** the admin must confirm first. The deletion is permanent and cannot be undone.

### 5.8 Newsletter

Visitors, mainly the tech community, subscribe with their email address and receive newsletters written by the owner. This keeps readers in contact with the personal brand.

#### How it works

1. The visitor enters an email address in a newsletter box: in the footer of every page or at the end of a blog post.
2. The visitor gets an email with a confirmation link, and presses it. Only then is the subscription active.
3. The admin writes a newsletter in the Admin Portal. It starts as a draft.
4. The admin checks the preview and sends a test email to their own address.
5. The admin presses send, sees how many subscribers will get it, and confirms.
6. All confirmed subscribers get the newsletter by email, with an unsubscribe link.

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| What is sent | Only newsletters that the admin writes. A new blog post never sends an email automatically | Yes (the content) |
| Where it is written and sent | In the Admin Portal | No |
| Frequency | No fixed schedule. The newsletter box says "No spam. Unsubscribe at any time." | No |
| Subscribe form | Email address only, no name | No |
| Confirmation link | Works for 7 days. If it is not used, the email address is deleted automatically, and the visitor can subscribe again | No |
| Unsubscribe | A link in every newsletter opens a page with one button. It takes effect immediately, and no reason is asked | No |
| Data after unsubscribing | The email address is deleted immediately. Only a count with the date is kept | No |
| Before sending | Draft, preview, test email to the admin, and a confirmation that shows the number of subscribers | No |
| Scheduled sending | None | No |
| Repeated sign-up | Every visitor sees the same message, "Check your email to confirm.", so nobody can find out whether an address is on the list. An address that is already confirmed gets no new email. An unconfirmed one gets a new link, and the old link stops working | No |
| Writing format | Markdown with a preview | No |
| Required to send | Subject and body | No |
| Required for a draft | Subject only | No |
| Images | Optional. JPG, PNG or WebP, maximum 5 MB each, maximum 10 per newsletter. Every image needs a description (alt text) | Yes (the images); the limits are fixed |
| Test email | At least one is required before sending. If the newsletter changes after the test, a new test is required | No |
| After the admin confirms sending | It cannot be stopped or taken back | No |
| Subscriber list | The admin can see it, search by email address, delete a subscriber and download the list as a CSV file. The admin can never add a subscriber, because the visitor must give consent | No |
| Sent newsletters | Kept in the Admin Portal with the date and the number of recipients. They cannot be edited or sent again, but can be copied into a new draft or deleted. There is no public page for them | No |
| Tracking | Opens and link clicks are not tracked. The admin sees only how many emails were sent and how many failed | No |
| Client name check | A newsletter cannot be sent while its subject or body contains the client name of a confidential project | No |

#### Unusual cases

- **Invalid email address:** the visitor sees an error, and nothing is saved.
- **Too many sign-up attempts or a suspected bot:** the sign-up is refused, and the visitor sees a message to try again later.
- **Confirmation link expired or no longer valid:** the page says so and shows the newsletter box to subscribe again.
- **Confirmation link pressed again after confirming:** the page says that the subscription is active.
- **Unsubscribe link used again after unsubscribing:** the page says that the address is not on the list.
- **Subscribing again after unsubscribing:** allowed, with a new confirmation.
- **No confirmed subscribers:** sending is not allowed; the admin sees an error. Drafts and test emails still work.
- **Sending with an empty required field or without a valid test:** not allowed; the admin sees an error.
- **Client name of a confidential project found:** the newsletter is not sent, and the admin sees an error. Newsletters that were already sent do not stop a project from being made confidential.
- **Wrong image type or too large, or an image without a description:** the admin sees an error, and the image is not added.
- **The address no longer works, or the person reports the newsletter as spam:** the address is deleted from the list automatically.
- **Temporary delivery problem:** the email is tried again. If it still cannot be delivered, it is counted as failed, and the address stays on the list.
- **Sending is interrupted:** it continues only with the subscribers who have not received it. Nobody gets it twice.
- **Deleting a subscriber, draft or sent newsletter:** the admin must confirm first. The deletion is permanent and cannot be undone.

### 5.9 Contact

Visitors send a message to the owner about a job, freelance work or anything else, without needing an account.

#### How it works

1. The visitor opens the Contact page, directly or from a button such as "Hire me" or "Send a message". The page has the contact form, the contact details and the booking calendar (see §5.6).
2. The visitor fills in the form and sends it. A thank-you message takes the place of the form.
3. The message is saved in the inbox of the Admin Portal with the status "New".
4. The admin gets an email about the new message, and the visitor gets an auto-reply.
5. The admin answers from their own email app, and changes the status of the message.

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| Required fields | Name, email, subject (Job, Freelance or Other) and message | No |
| Message length | 10 to 3,000 characters | No |
| Attachments | None. Visitors cannot send files | No |
| Budget | Optional, shown only for the subject "Freelance". The visitor chooses from a list of ranges in USD | Yes (the ranges). The ranges at the start: deferred |
| Subject already selected | "Job" from "Hire me" (see §5.1), "Freelance" from a package (see §5.4). The visitor can change it | No |
| Package name | When the visitor comes from a package, its name is sent with the message. The visitor can see it and remove it (see §5.4) | No |
| Changing the subject from "Freelance" | The budget and the package name are then not sent | No |
| Thank-you message | Shown on the same page. For "Job" it also has the CV download button, for "Freelance" the "Book a call" button | No |
| Contact details on the page | Email, LinkedIn, GitHub, city and country, and time zone. Never the phone number. Empty details are not shown, but the email address is required | Yes (the details); which ones are shown is fixed |
| Privacy note | Below the form: "Your details are used only to reply to you. You can ask for their deletion at any time." There is no tick box. Sending a message never subscribes the visitor to the newsletter | No |
| Replying | From the admin's own email app. "Reply" on the notification email goes directly to the visitor's address. Replies cannot be sent from the Admin Portal | No |
| Message status | New, Replied or Archived. Only the admin changes it, by hand, from any status to any other | Yes (per message); the three statuses are fixed |
| Auto-reply | A short thank-you that says how soon the owner usually replies. The text at the start is in [settings-registry.md](../02-architecture/settings-registry.md#admin-settings). It never contains a copy of the visitor's message, so the form cannot be used to send spam to others. The client name check also runs on this text | Yes (the text) |
| IP address | Not saved with the message. Used only to stop spam, and kept for at most 1 hour | No |
| How long messages are kept | Until the admin deletes them. Nothing is deleted automatically | No |
| Sending limit | Maximum 3 messages per hour from the same visitor, plus an automatic check against bots | No |
| Inbox | Newest first. Filter by status and subject, search by name and email. The admin cannot edit what the visitor wrote. There is no CSV download | No |
| How messages are counted | Messages per month, by subject. The number stays when a message is deleted, because it contains no name or email. A message deleted as "Spam" is taken out of the number | No |

#### Unusual cases

- **Too many messages or a suspected bot:** the message is not accepted or saved. The visitor sees an error and the owner's email address.
- **Required field empty or a value not valid:** the message is not sent, and an error is shown next to that field. What the visitor wrote stays in the form.
- **Sending fails:** the visitor sees an error and the owner's email address. What the visitor wrote stays in the form.
- **The notification email or the auto-reply cannot be delivered:** the message is still in the inbox, and the visitor still sees the thank-you message. The email is tried again. If it still fails, the message gets a mark in the inbox. For the auto-reply, the mark warns that the visitor's address may be wrong.
- **No CV uploaded:** the thank-you message has no CV download button (see §5.1).
- **Removing the owner's email address from the contact details:** not allowed; the admin sees an error.
- **Deleting a message:** the admin must confirm first, and can mark it as "Spam". The deletion is permanent and cannot be undone.

### 5.10 Admin Portal

Used by the single admin only. The rules for each kind of content are in §5.1–§5.9.

#### Required capabilities

- **Manage content:** profile, experience, education, skills, CV, projects, products, services, packages, work process, FAQ, testimonials, blog posts and the text of the Privacy page.
- **Messages:** the inbox, the budget ranges and the auto-reply text (see §5.9).
- **Newsletter:** drafts, sent newsletters and the subscriber list (see §5.8).
- **Dashboard**, with these numbers and lists:
  - visits, CV downloads and "Visit product" clicks
  - messages and call bookings by subject, and cancelled bookings
  - total subscribers, new subscribers and unsubscribes
  - number of messages with the status "New", and a list of scheduled content
- **Visitor data requests:** find, download and delete the data of one visitor.
- **Settings:** the email address that receives the admin notifications (see §4).
- **Login and security:** change the login email, password and two-factor device, make new recovery codes, and see the last 10 logins.

#### How it works

1. The admin logs in with email, password and a two-factor code.
2. The dashboard opens with the numbers of the current month.
3. The admin manages content, messages and the newsletter.
4. The admin logs out, or is logged out automatically after a time without activity.

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| Forgotten password | A reset link is sent to the login email address and works for 60 minutes. The two-factor code is still needed after the reset | No |
| Recovery codes | 10 codes are given during setup. Each works once, in place of the two-factor code | No |
| Failed logins | After 5 failed attempts from the same IP address, login from that address is blocked for 15 minutes. Login from other addresses still works. An email is sent to the login email address | No |
| Automatic logout | After 2 hours without activity. There is no "Remember me" | No |
| Dashboard period | The current month, compared with the previous month. Any earlier month can be chosen | No |
| Visit numbers | Total visits per month, the 5 most visited pages, and where visitors came from, including the links in job applications. Details are only in the separate analytics tool | No |
| Visitor data requests | A search by email address shows all messages and the subscription of that person together. The admin can download them in one file, or delete them all at once. Call booking data is deleted separately in the booking service | No |
| Changing the login email, password or two-factor device | Needs the current password and a two-factor code. A new email address works only after the admin presses the link sent to it. After a change, all other devices are logged out | No |
| New recovery codes | The admin can make new codes at any time. The old codes then stop working | No |
| Client name check | Runs on all public text of the site: projects, testimonials, blog posts, profile, experience, education, skills, products, services, packages, work process, FAQ and the Privacy page, on image descriptions (alt text), on the auto-reply text, and on newsletters. Text inside the CV file and inside images is not checked; the admin checks it | No |
| How the client name check compares names | It looks for the client name and the other names (§5.2) of every confidential project, also of drafts. It looks for whole words, and capital and small letters are treated as the same | No |
| Privacy page | The text is checked by the admin before the launch of the MVP. It cannot be saved empty | Yes (the text) |
| Fixed interface text | Button names, menu items, form labels, errors and messages such as "No projects found" are fixed in the code. The admin cannot change them | No |
| Title and description for search engines | Made automatically from the content of the page | No |
| Activity log | None. Only the time and device of the last 10 logins are shown | No |

#### What the admin can never do

- Delete the admin account or add a second admin.
- Turn off two-factor authentication.
- Edit what a visitor wrote in a message.
- Add a subscriber.
- Edit a sent newsletter or send it again.
- Publish the client name of a confidential project.

#### Unusual cases

- **Two-factor device lost:** the admin uses a recovery code.
- **Two-factor device and all recovery codes lost:** two-factor authentication can be reset only on the server, never through the website.
- **Client name of a confidential project found in public text:** the content is not saved or published, and the admin sees an error. A project cannot be made confidential while other public content contains its client name.
- **Visit or booking numbers cannot be loaded:** "Not available" is shown in that place, never zero. The rest of the dashboard works normally.
- **Content is saved, but the Public Website is not updated:** the saved content is kept, and the update is tried again automatically. If it still fails, the admin sees a warning and a "Try again" button.
- **Leaving a page with unsaved changes:** the admin sees a warning first.
- **Automatic logout is near:** a warning is shown 5 minutes before, and the admin can extend the session. If the admin is logged out, unsaved changes are lost.
- **The same content is edited in two tabs or devices:** the later save is refused, and the admin sees that the content has changed in the meantime.

---

## 6. Revenue model

Not applicable. The site has no revenue model: no plans, no prices to pay on the site and no payments (see §1 and §7).

---

## 7. Product boundaries — what we will not do

These boundaries are permanent, not only for the first version. To change one, this overview must be changed first.

1. **No other languages** — the site is for international remote jobs and clients, and English is enough for them.
2. **No visitor accounts** — nothing on the site needs a login, and accounts would mean storing more personal data.
3. **No blog comments** — handling spam takes time. Readers can use the contact form.
4. **No payments** — contracts and payments for client work happen outside the site.
5. **No second admin and no other roles** — one person runs the site.
6. **No tracking that needs a cookie banner** — to protect the privacy of visitors.
7. **No mobile app** — the responsive website is enough.
8. **No advertising, sponsored posts or guest posts** — the site shows only the owner's own work and writing.
9. **No unapproved feature expansion** — anything outside this document must be approved by the product owner first.

---

## 8. Success metrics

Success is measured by how many people get in touch, not by the number of visits. The results are reviewed 3 months after launch. Target numbers: deferred.

### Main metrics

| Metric | What it tells us |
|---|---|
| Contact messages per month, Job and Freelance separately | Whether the site brings in job offers and freelance clients. "Other" messages do not count as success |
| Call bookings per month, Job and Freelance separately | Whether visitors are interested enough to talk. "Other" and cancelled bookings do not count as success |
| Interviews, job offers and freelance projects that came from the site | The real result. The owner keeps this count by hand, outside the site |

### Supporting metrics

| Metric | What it tells us |
|---|---|
| CV downloads | Whether recruiters are interested in the profile |
| Visits from the links in job applications | Whether employers open the site after an application |
| "Visit product" clicks | Whether visitors are interested in the owner's products |
| Newsletter subscribers | Whether readers want to stay in contact |
| Blog visits from search engines | Whether the articles are found by new readers |

---

## 9. Release scope

| Release | Includes |
|---|---|
| **MVP (v0.1)** | Profile and Career (§5.1), Projects and Case Studies with confidential mode (§5.2), Contact (§5.9). Pages: Home, About, Projects, Case Study, Contact, Resume and Privacy. Basic search engine optimization and the quality targets (§4). Admin Portal (§5.10) for these parts: content, message inbox, settings, login with two-factor authentication, and a small dashboard (visits, including visits from the links in job applications, CV downloads, and messages by subject). Daily backups, and alerts when the site is down, an error occurs or a backup fails |
| **Next (v0.2)** | Services and Packages (§5.4), Testimonials (§5.5), Call Booking (§5.6), Products (§5.3), with their parts of the Admin Portal and their dashboard numbers |
| **Later** | Not scheduled, in this order: Blog (§5.7), with scheduled publishing for posts and projects; then Newsletter (§5.8), with the tool that finds, downloads and deletes all data of one visitor. Both with their parts of the Admin Portal and their dashboard numbers |

- **The goal of the MVP:** a site whose link can be put in job applications.
- **Numbers are counted from the launch of the MVP**, so that the results can be reviewed 3 months after launch (see §8).
- **Capabilities that are not released yet are completely hidden:** no buttons, menu items, sections or "Coming soon" texts for them. The status text "Coming soon" of a product (§5.3) is not affected.
- **The main buttons on the Home page in the MVP:** "Hire me" and "Download CV". "Book a call" appears with Call Booking in v0.2.
- **Until scheduled publishing is released**, a project is only a draft or published.
- **Until the tool for visitor data is released**, the admin handles these requests by hand, by searching the inbox by email address.

Detailed breakdown: [roadmap.md](roadmap.md).

---

## 10. Deferred decisions

Intentionally not decided yet. Do not assume answers. This table lists only the main product-level topics. The full list is [open-questions.md](open-questions.md). If the two differ, open-questions.md is correct.

| Topic | Decide when |
|---|---|
| Domain name | Before the MVP launch |
| Which 3–5 projects become case studies, and which are confidential | Before the MVP launch |
| Budget ranges in the contact form at the start | Before the MVP launch |
| Who the testimonials will come from | Before v0.2 |
| Days and hours for calls | Before v0.2 |
| Target numbers for the success metrics | After the first 3 months of results |

---

## 11. Vision

In 2–3 years, the site is the owner's main way to get remote jobs and freelance work. Over time, the owner's own SaaS products and writing become more important.

Priorities, in this order:
1. **Trust** — proof from real work.
2. **Speed** — the site is fast.
3. **Simplicity** — the site is easy to use.
4. **Visitor privacy.**
