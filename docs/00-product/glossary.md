# Glossary

Domain terms used in Priom Bhowmik Portfolio. Use these exact words in code, UI and docs. Code names are the intended identifiers. Confirm or adjust them when the related feature is built.

The full rules are in the linked section of the overview. The meanings here are short forms.

## Users & accounts

| Term | Meaning | In code |
|---|---|---|
| Visitor | Anyone who opens the Public Website. Has no account and never logs in. There is no "User" in this product: say Visitor or Admin | `visitor` |
| Admin | The single person who runs the site and logs in to the Admin Portal. Also called "the owner" in the overview, when it means the person the site presents. [§3](overview.md#3-target-users) | `admin` |
| Recovery Code | A one-time code that replaces the two-factor code. [§5.10](overview.md#510-admin-portal) | `recovery_code` |

## Profile & career

| Term | Meaning | In code |
|---|---|---|
| Profile | The owner's name, headline, texts, photo and contact details. There is exactly one. [§5.1](overview.md#51-profile-and-career) | `profile` |
| Story | The long text about the owner on the About page. Not the short bio on the Home page | `story` |
| Experience | One job in the owner's work history | `experience` |
| Education | One degree or course in the owner's education | `education` |
| Skill | One thing the owner can do, with a Skill Category and a Skill Level. Not a Tech Tag | `skill` |
| Skill Category | A group of Skills, e.g. Backend | `skill_category` |
| Skill Level | Expert, Advanced or Familiar | `level` |
| CV | The PDF file that visitors download. Not the Resume Page | `cv` |
| Resume Page | The web page built automatically from Profile, Experience, Education and Skills. Not the CV file | `resume` |
| CV Download | One counted download of the CV | `cv_download` |
| Available for Work | The badge that the Admin turns on or off. It does not affect "Hire me" or "Book a call" | `available_for_work` |

## Projects

| Term | Meaning | In code |
|---|---|---|
| Project | One piece of the owner's work, of the type Client, SaaS or Open source. Not a Product. [§5.2](overview.md#52-projects-and-case-studies) | `project` |
| Case Study | The optional detailed part of a Project, with its own page. Never exists without a Project | `case_study` |
| Tech Tag | A technology label on a Project, used as a filter. Not a Post Tag and not a Skill | `tech_tag` |
| Screenshot | A picture of the product in a Project. Hidden for a Confidential Project | `screenshot` |
| Diagram | An uploaded image that explains the solution. Allowed in a Confidential Project | `diagram` |
| Confidential Project | A Project under an NDA, whose client name, cover image, screenshots and links are hidden | `is_confidential` |
| Client Name | The client for whom a Project was done, not the owner's employer. Only the Admin sees it | `client_name` |
| Other Client Names | Short forms or other spellings of a Client Name, used by the Client Name Check | `client_aliases` |
| Client Name Check | The check that stops public text from containing the Client Name of a Confidential Project. [§5.10](overview.md#510-admin-portal) | `client_name_check` |

## Products, services & testimonials

| Term | Meaning | In code |
|---|---|---|
| Product | One of the owner's own SaaS products, shown as a card. The same work can also be a Project (how it was built). [§5.3](overview.md#53-products) | `product` |
| Product Status | Live, Beta or Building. Not Visibility | `status` |
| Product Click | One counted click on "Visit product" | `product_click` |
| Service | One thing the owner offers to freelance clients. [§5.4](overview.md#54-services-and-packages) | `service` |
| Deliverable | One result that the client gets from a Service | `deliverable` |
| Package | An offer with features and an optional price. Not connected to a Service | `package` |
| Highlighted Package | The one Package with the label "Recommended". Not Featured | `is_highlighted` |
| Work Process Step | One step in the explanation of how the work goes | `process_step` |
| FAQ Entry | One question with its answer | `faq_entry` |
| Testimonial | The opinion of a person who worked with the owner, added by the Admin. [§5.5](overview.md#55-testimonials) | `testimonial` |

## Content states

| Term | Meaning | In code |
|---|---|---|
| Draft / Scheduled / Published | The states of a Project and a Post. Only a Published one is public | `draft`, `scheduled`, `published` |
| Visible / Hidden | The states of a Product, Service, Package and Testimonial. These have no drafts and no schedule | `is_visible` |
| Featured | Also shown on the Home page, up to a fixed maximum per kind of content | `is_featured` |
| Preview | How unpublished content will look on the site. Only the Admin sees it | `preview` |

## Contact & calls

| Term | Meaning | In code |
|---|---|---|
| Contact Message | What a Visitor sends with the contact form. Its status is New, Replied or Archived. [§5.9](overview.md#59-contact) | `contact_message` |
| Subject | Job, Freelance or Other, for a Contact Message or a Call Booking. Not the subject line of a Newsletter | `subject_type` |
| Budget Range | An amount in USD that a Visitor can choose for the Subject Freelance | `budget_range` |
| Auto-reply | The email that a Visitor gets after sending a Contact Message | `auto_reply` |
| Inbox | The list of Contact Messages in the Admin Portal | `inbox` |
| Call Booking | A booked 30-minute video call. Its details are kept only in the Booking Service. [§5.6](overview.md#56-call-booking) | `call_booking` |
| Booking Service | The external service that runs the calendar, the bookings and their emails | `booking_service` |

## Blog & newsletter

| Term | Meaning | In code |
|---|---|---|
| Post | One article on the Blog. [§5.7](overview.md#57-blog) | `post` |
| Post Category | The one category of a Post | `post_category` |
| Post Tag | A label on a Post, 0 to 5 per Post. Not a Tech Tag | `post_tag` |
| Excerpt | The short text that introduces a Post in lists | `excerpt` |
| Newsletter | One email that the Admin writes and sends to all confirmed Subscribers. [§5.8](overview.md#58-newsletter) | `newsletter` |
| Subscriber | A person who entered an email address for the Newsletter. Gets it only after pressing the confirmation link | `subscriber` |

## Numbers & data requests

| Term | Meaning | In code |
|---|---|---|
| Dashboard | The first page of the Admin Portal, with the key numbers of a month. [§5.10](overview.md#510-admin-portal) | `dashboard` |
| Visit | One visit to the Public Website, counted by the analytics tool | `visit` |
| Source Page | The page where a CV Download or a Product Click happened | `source_page` |
| Visitor Data Request | A Visitor's request for a copy, a correction or the deletion of their data | `data_request` |

## Surfaces

| Term | Meaning | In code |
|---|---|---|
| Public Website | The site that everyone can open. [§4](overview.md#4-product-surfaces) | `website` |
| Admin Portal | The management app, for the Admin only | `admin` |
