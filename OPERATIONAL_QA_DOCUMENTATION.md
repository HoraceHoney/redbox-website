# THE RED BOX — EXECUTIVE & OPERATIONAL Q&A SPECIFICATION
**Scope:** Verified Answers to the 10 Core Governance & Website Operations Questions  
**Document Type:** 1-Page Technical & Operational Briefing (Zero Images)  
**Reference Document:** Operational Governance Playbook & Meeting Agenda Technical Specifications  
**Audience:** Executive Leadership, Brand & Operations Syndicate, Engineering Team  

---

### Q1: CMS & Media Management — How do staff update banners, testimonials, and media without coding?
* **Answer:** All customer-facing promotional assets are managed autonomously through the Localhost Admin Console (`admin.html`):
  * **Hero Banners & Slider:** In `view-homepage`, staff update slide tags (e.g., *1000°F Flame Craft*), titles, descriptions, display durations (default 5.5s), and link high-res banners (1920x772px) or WebM videos.
  * **Guest Testimonials:** In `view-testimonials`, staff add or edit diner names, branch visited, 1–5 star ratings, review quotes, and publication toggles.
  * **Media Library:** In `view-media`, staff drag-and-drop photos into organized directories (`/dishes`, `/banners`, `/kitchen`). The engine auto-optimizes to high-density WebP and generates a 1-click URL (`assets/images/...`) for instant embedding.
  * **Publishing:** Changes commit directly to JSON storage (`data/slides.json`, `data/testimonials.json`) and reflect immediately upon browser reload (<1s).

### Q2: Restaurant Operations — How are menu items added, prices updated, and branch menus synchronized?
* **Answer:** Governed under `view-menu` across 271 dishes and 28 categories:
  * **Adding & Editing Dishes:** Modal inputs capture dish name, category, base price (INR), dietary type (Veg / Non-Veg / Egg), spice index (Mild / Medium / Fiery), and photo path.
  * **Global Catalog Sync:** The site operates on a centralized Master Menu (`data/menu.json`). Any price modification propagates globally across `menu.html` and delivery modals in real time.
  * **Branch-Specific Variations:** Handled via `menuRegion` tagging in `data/branches.json` (e.g., `india-south` vs `india-north`) for regional dishes, paired with dedicated Swiggy and Zomato deep-links per branch for local stockouts.

### Q3: Bookings & Catering CRM — How are table reservations and corporate catering leads managed?
* **Answer:**
  * **Table Reservations (`view-reservations`):** Real-time log of customer bookings detailing diner name, phone, branch location, party size, and meal slot. Staff toggle status pills (*New*, *Confirmed*, *Seated*, *Completed*, *Cancelled*) with automated notifications.
  * **Catering Inquiries (`view-catering`):** Captures requests from the `catering.html` calculator, displaying exact headcounts, package tier (*Bulk Meal Boxes* @ ₹350/head vs. *Live Wok Counter* @ ₹650/head), estimated cost, and kitchen proximity. Staff follow a 6-stage pipeline: *New Inquiry → Coordinator Assigned → Custom Quote → Advance Paid → Kitchen Brigade Dispatched → Closed*.

### Q4: Content Storytelling & Blogs — How are brand articles and culinary stories published?
* **Answer:** Managed under `view-about` (persisted in `data/blogs.json`). Staff compose headlines, author syndicates, publication dates, excerpts, and body text. Toggling the "Published" switch instantly deploys the post to the story carousel on `about.html#stories` and `blog.html`.

### Q5: CRM & Franchise Pipeline — Where do general inquiries and investor applications route?
* **Answer:**
  * **General Enquiries (`view-enquiries`):** Captures customer feedback and support queries, filterable by date, branch, and subject.
  * **Franchise Pipeline (`view-franchises`):** Captures investor submissions from `franchise.html`, detailing net worth, investment format (*₹22–27L Turnkey Kiosk* vs. *₹40–50L Dine-In*), target city, and F&B experience.
  * **Departmental Triage:** Inquiries auto-route to designated syndicates (Franchise → Business Development; Catering → Central Kitchen; Quality → QA Council) with timestamped internal staff notes.

### Q6: Marketing & Promotions — Can the marketing team launch discount offers autonomously?
* **Answer:** Yes, via 100% zero-code control in `view-promotions`. Marketing staff configure campaign titles, promo codes (e.g., `REDWOK20`), discount percentages (20% OFF), minimum order thresholds, and validity dates. Activating an offer immediately injects the announcement bar across all site headers and binds an automatic clipboard-copy script to Swiggy/Zomato checkout buttons.

### Q7: System Governance & User Roles — How are permissions enforced and responsibilities bounded?
* **Answer:** Enforced via 4 Role-Based Access Control (RBAC) tiers in `view-users`:
  * **1. Super Admin:** Complete system governance, user provisioning, financial models, and database sync.
  * **2. Content Manager:** Unrestricted access to banners, menu items, reviews, blogs, and marketing promos.
  * **3. Store / Kitchen Manager:** Restricted access to local branch hours, reservations, and localized catering leads.
  * **4. Auditor:** Read-only access to audit logs, customer feedback, and compliance reporting.
  * **Domain Separation:** Brand staff manage contact info, store hours, and emergency maintenance mode; engineering handles DNS, SSL certificates, payment credentials, and backend schemas.

### Q8: Live Site Verification & Audit Logging — How quickly do changes propagate and how are they verified?
* **Answer:** Content rows provide a *'View on Live Site ↗'* direct verification link. Changes reflect in <1 second on localhost and within 30–60 seconds on CDN edge servers (Cloudflare). Edits follow a two-tier model (Staged Draft → Super Admin Live Publish), with every transaction logged in `view-audit` recording admin user ID, timestamp, and field-level diffs.

### Q9: Operational Responsibility Matrix (RACI Matrix)
| Operational Domain / Task | Brand & Ops Team | Website Dev Team | RACI Assignment |
| :--- | :--- | :--- | :--- |
| **Menu Items, Prices & Dietary Tags** | Responsible (Primary) | Consulted (Escalations) | Ops: Accountable & Responsible |
| **Branch Coordinates & Store Timings** | Responsible (Primary) | Informed | Ops: Accountable & Responsible |
| **Hero Banners & Promo Codes** | Responsible (Primary) | Informed | Ops: Accountable & Responsible |
| **Catering Leads & Table Bookings** | Responsible (Daily Triage) | Informed | Ops: Accountable & Responsible |
| **Server Uptime & Hosting Deployments** | Informed | Responsible (24/7 Monitoring) | Dev: Accountable & Responsible |
| **4s Fallback Engine, Core Code & Security** | Informed | Responsible (Primary) | Dev: Accountable & Responsible |
| **Third-Party API & Webhook Integrations** | Consulted (Business Rules) | Responsible (Implementation) | Joint Governance |

### Q10: Handover, Staff Training & Technical Support SLA
* **Answer:** Staff receive a 90-minute live interactive training session and video guides covering menu updates, slider editing, and CRM triage. Future technical escalations are managed via `support@theredboxfood.com` under binding SLAs:
  * **Severity 1 (Critical — Site down, server crash, broken checkout):** `< 15 min` response | `< 2 hr` resolution.
  * **Severity 2 (Major — Form submission failure, CMS sync blockage):** `< 1 hr` response | `< 8 hr` resolution.
  * **Severity 3 (Minor — Styling adjustments, general inquiries):** `< 4 hr` response | `< 24 hr` resolution.

---
*End of Operational Q&A Documentation — The Red Box Digital Platform Governance (Page 1 of 1)*
