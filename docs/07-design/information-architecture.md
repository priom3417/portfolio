---
doc: information-architecture
status: approved
updated: 2026-12-17
---

# Information Architecture

Which pages each surface has and how the user moves between them. Built from [overview §4–§5](../00-product/overview.md#4-product-surfaces).

Release tags: *(v0.2)*, *(Later)*. Items without a tag are MVP. An item is completely hidden until its release ([overview §9](../00-product/overview.md#9-release-scope)).

## Public Website

What each page shows: [overview §4](../00-product/overview.md#pages-of-the-public-website).

### Pages and their main call to action

| Page | Main call to action | Opened from |
|---|---|---|
| Home | "Hire me" and "Download CV". "Book a call" *(v0.2)* | The name in the header |
| About | "Download CV" and "Hire me" | Header menu |
| Projects | "Hire me" | Header menu |
| Case Study | "Hire me", with a link back to Projects | A project card |
| Products *(v0.2)* | "Visit product" | Header menu |
| Services *(v0.2)* | "Book a call" | Header menu |
| Blog, and one page per Post *(Later)* | Set in the spec of the Blog | Header menu |
| Resume | "Download CV" and "Hire me" | Header menu |
| Contact | "Send message" in the form | Header menu, and every "Hire me" button |
| Privacy | A button to the Contact page | Footer |
| 404 | Buttons to the Home and Projects pages | An address that does not exist |

- "Hire me" opens the Contact page as described in [overview §5.1](../00-product/overview.md#51-profile-and-career).
- "Download CV" is hidden when there is no CV ([overview §5.1](../00-product/overview.md#51-profile-and-career)). "Hire me" is then the only main button.
- The pages that the links in newsletter emails open *(Later)* are set in the spec of the Newsletter.

### Header

The same on every page, in this order:

1. The name "Priom Bhowmik", which opens Home
2. The menu: About · Projects · Products *(v0.2)* · Services *(v0.2)* · Blog *(Later)* · Resume · Contact
3. The light / dark switch ([visual-design.md](visual-design.md#light--dark-mode))
4. The "Hire me" button

On a small screen the menu moves behind a ☰ button, and "Hire me" stays visible in the header.

### Footer

- Social links: LinkedIn and GitHub
- Link to the Privacy page
- Newsletter box *(Later)*

## Admin Portal

Built with Filament ([ADR 0002](../03-decisions/0002-admin-portal-and-login.md)). For the Admin only.

### Before login

Log in (email, password, then the two-factor code or a Recovery Code), forgotten password, and reset password. No menu.

### Main menu

| Menu item | What it opens | Source |
|---|---|---|
| Dashboard | The key numbers of a month | [§5.10](../00-product/overview.md#510-admin-portal) |
| Messages, with the number of messages with the status "New" | The Inbox | [§5.9](../00-product/overview.md#59-contact) |
| **Projects:** Projects, Tech Tags | Projects with their Case Studies, and the list of Tech Tags | [§5.2](../00-product/overview.md#52-projects-and-case-studies) |
| **Profile:** Profile, Experience, Education, Skills, Skill Categories, CV | The content of the Home, About and Resume pages | [§5.1](../00-product/overview.md#51-profile-and-career) |
| Privacy Page | The text of the Privacy page | [§5.10](../00-product/overview.md#510-admin-portal) |
| Settings | The values in [settings-registry.md](../02-architecture/settings-registry.md#admin-settings) | [§5.10](../00-product/overview.md#510-admin-portal) |

Names in bold are groups: they open no page of their own.

These come with their release. Their place in the menu is set in their feature specs:

- *(v0.2)* Products, Services, Packages, Work Process, FAQ, Testimonials
- *(Later)* Posts, Post Categories, Post Tags, Newsletters, Subscribers, Visitor Data Requests

### Account menu (header)

- Login and security: the capabilities are in [overview §5.10](../00-product/overview.md#required-capabilities)
- Log out

### First screen after login

The Dashboard, with the numbers of the current month.
