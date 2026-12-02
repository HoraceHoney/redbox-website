# THE RED BOX — WEBSITE STRUCTURE & FUNCTIONAL DOCUMENTATION
**Project:** The Red Box Web Application & Backoffice Administration Console  
**Document Type:** Technical & Functional System Documentation (2-Page Specification)  
**Media Policy:** Strict Text-Only Specification (Zero Images)  
**Target Environments:** Localhost Production Build (`server.js` / `server.py`) & Cloud Backend (Render API)

---

## PAGE 1 — SYSTEM ARCHITECTURE, CODEBASE STRUCTURE & CUSTOMER PORTALS

### 1. Executive Summary & Core Mission
The Red Box is a high-volume quick-service restaurant (QSR) web platform engineered for an authentic Indo-Chinese culinary brand. The digital ecosystem serves two primary user classes:
1. **End Consumers:** Browsing 270+ catalog items, discovering 53+ operational branches across 17 regional clusters, tracking packaging heat-retention engineering, calculating catering budgets, and routing orders to delivery aggregators (Swiggy / Zomato).
2. **Backoffice Administrators:** Managing live catalog pricing, branch coordinates, hero slider media, catering RFQs, franchise investment pipelines, and table bookings.

---

### 2. Technical Architecture & Design System
* **Client Frontend Stack:** Semantic HTML5, Tailwind CSS utility framework, Vanilla ES6 JavaScript (`app.js`), Lucide SVG vector icon system, and Leaflet.js with OpenStreetMap cartography.
* **Backend & Local Host Stack:** Zero-dependency Node.js HTTP server (`server.js`) and Python 3 HTTP server (`server.py`) featuring native MIME-type resolution, CORS headers, and route rewriting for clean admin URLs.
* **Design System & Palette:** Traditional Imperial Chinese aesthetic modernized for mobile responsive commerce.
  * *Primary Palette:* Brand Red (`#D9232D`), Lacquer Red (`#C41E3A`), Imperial Gold (`#C5A059`), Dark Slate (`#1C1D1F`), Ivory Canvas (`#FAF7F2`), Warm Cream (`#F4EFE6`).
  * *Typography:* Cinzel & Playfair Display (Luxury Serif Headings), Montserrat & Space Grotesk (Subheadings & Metrics), Plus Jakarta Sans (Body Typography).
  * *Motifs:* Custom SVG dragon lattice watermarks and elevated ivory surface cards.

---

### 3. Repository & Directory Structure
```
redbox/
├── index.html            # Main Customer Homepage with Hero Slider & Section Showcases
├── menu.html             # Interactive 271-Dish Food Catalog with Multi-Tier Filters
├── branches.html         # 53+ Outlets Geolocation Hub with Leaflet Map (outlets.html redirects here)
├── thebox.html           # Proprietary 45-Min Thermal Packaging Engineering Breakdown
├── story.html            # Culinary Heritage & Brand Expansion Timeline (also about.html)
├── catering.html         # Corporate Catering & Live Wok Estimator with Proximity Logic
├── franchise.html        # Investor ROI Calculator, Unit/Master Economics & Application Form
├── admin.html            # Full Localhost Admin Console SPA (also aliased under admin/index.html)
├── app.js                # Core Client Engine (Resilient API Sync, Modals, State, Toasts)
├── styles.css            # Custom Dragon Watermark Layouts, Elevated Cards & Animations
├── server.js             # Zero-dependency Node.js Web Server with CORS & Admin Routing
├── server.py             # Python 3 Localhost Web Server
├── start_server.bat      # Windows One-Click Batch Launcher
├── package.json          # Node.js NPM Configuration
├── data/
│   ├── branches.json     # 53 Verified Outlets with Lat/Long, Address & Aggregator Links
│   └── menu.json         # 271 Dishes across 28 Indo-Chinese Culinary Categories
└── assets/               # Local Media Assets (Logos, Icons, Videos, Backgrounds)
```

---

### 4. Resilient Data Flow & Failover Mechanics
The application implements an offline-first, failover-tolerant synchronization engine:
* **Dual-Layer Data Fetching:** `app.js` dispatches asynchronous fetch requests to the remote backend (`https://redbox-admin-backend.onrender.com/api`).
* **4-Second Racing Fallback:** If the remote cloud API fails to respond within 4,000 milliseconds (e.g., cold starts or network drops), the engine automatically falls back to verified local static JSON caches (`data/branches.json` and `data/menu.json`).
* **Client-Side State Storage:** Dynamic hero slider settings, table booking drafts, and user preferences are persisted in browser `localStorage` ensuring zero downtime during local presentations.

---

### 5. Primary Customer Portal Functions

| Module | Primary File | Core Functional Capabilities |
| :--- | :--- | :--- |
| **Homepage** | `index.html` | Autoplay 1000°F Wok-Hei video background / banner carousel; dynamic promotional announcement bar; chef new releases; bestseller showcase with spice and dietary badges; live outlet locator preview; table booking modal trigger. |
| **Food Menu Catalog** | `menu.html` | Real-time text search across 271 items; 28 category tab filters (Soups, Dim Sums, Momos, Baos, Rice, Noodles, Gravies, Sizzlers, Combos, Beverages, Desserts); dietary toggles (All, Pure Veg, Non-Veg); dish detail modals showing portion sizes and allergen tags; direct Swiggy/Zomato dispatch. |
| **Branch Geolocation Hub** | `branches.html` | Interactive Leaflet map displaying 53+ pins across 17 regional clusters (Chennai, Bangalore, Hyderabad, Coimbatore, etc.); geolocation distance calculation; operational hours; dine-in/takeaway indicators; one-click Google Maps GPS directions and delivery links. |

---

<div style="page-break-after: always;"></div>

## PAGE 2 — SPECIALIZED MODULES, BACKOFFICE ADMIN CONSOLE & OPERATIONS

### 6. Specialized Customer Modules & Business Workflows

#### A. Packaging Engineering Hub (`thebox.html`)
Dedicated technical showcase highlighting the proprietary "Red Box" container:
* **Interactive Hotspot Inspection:** Hotspots mapped to key engineering innovations.
* **45-Minute Thermal Barrier:** Multi-layer thermal reflective walls holding temperature above 65°C without condensation or sogginess.
* **Origami Interlocking Closure:** Zero-staple, leak-proof fold-lock mechanism preventing sauce spills during transit.
* **Virgin Eco-Board & Unfoldable Plate:** 100% biodegradable food-grade board engineered to unfold into a clean dining plate.

#### B. Catering & Event Budget Calculator (`catering.html`)
* **Proximity Fulfillment Bar:** Calculates real-time distance between user address and the nearest operational kitchen hub.
* **Two Service Packages:** *Bulk Corporate Meal Boxes* (minimum 20 pax) and *Live Wok Counter Experience* (minimum 100 pax with portable high-heat wok burners).
* **Interactive Estimator:** Live calculation of estimated investment based on headcount and menu tiers with automated quote form routing.

#### C. Franchise & Investor Portal (`franchise.html`)
* **Business Model Breakdown:** Turnkey Kiosk vs. Dine-In Formats (₹22–27 Lakhs initial Capex; 300–600 sq.ft requirement; ~1.8 years average payback period; strong EBITDA margins).
* **Turnkey Support Pillars:** Centralized sauce batching, automated wok induction cookers, staff training, and POS supply-chain integration.
* **Multi-Step Application Pipeline:** Captures applicant net worth, business experience, preferred territory, and site availability.

#### D. Culinary Heritage & Brand Story (`about.html` / `story.html`)
* **Brand Timeline:** Chronological journey from single 2015 pilot kiosk to 53+ locations.
* **Culinary Philosophy:** Strict "No MSG, No Synthetic Food Colorings" commitment paired with traditional high-heat Wok-Hei cooking methods.

---

### 7. Administrative Backoffice Console (`admin.html`)
The Admin Console operates as a lightweight Single Page Application (SPA) offering complete backoffice governance:

```
[ Admin Console Navigation ]
├── 1. Dashboard Overview        → Live KPI counters (53 Branches, 271 Dishes, Active Bookings, Leads)
├── 2. Homepage CMS              → Hero banner/video slide manager, announcement bar, bestsellers config
├── 3. Branch Management CRM     → Add/Edit/Delete branches, GPS coordinates, operating hours, delivery links
├── 4. Menu Catalog Management   → Add/Edit/Delete 271 dishes, price updates, category sorting, stock toggles
├── 5. Table Reservations        → Manage customer table requests, guest headcounts, confirmation toggles
├── 6. Customer Enquiries CRM    → Review contact messages, categorize leads, export customer records
├── 7. Franchise Pipeline        → Screen investor profiles, capital commitments, and location feasibility
├── 8. Catering RFQ Pipeline     → Review guest headcount, customized menus, and fleet dispatch logistics
├── 9. Careers & Openings        → Manage job vacancies and applicant tracking
├── 10. Testimonials & Reviews   → Moderate customer feedback and rating displays
├── 11. Promotions & Coupons     → Configure discount banners and seasonal campaign codes
├── 12. Global Website Settings  → Update business contact data, emergency maintenance mode switch
├── 13. System Audit Trail       → Chronological security log of administrative record changes
└── 14. Remote Sync Engine       → One-click sync button between local storage and remote Render database
```

---

### 8. Summary of Functional Specifications

| Subsystem | Functional Scope | Technical Implementation |
| :--- | :--- | :--- |
| **Routing & Navigation** | Transparent-to-solid floating navbar; compact mobile drawer; deep-linking. | Pure CSS backdrop-filter, scroll listeners, zero dependencies. |
| **Order Aggregation** | Multi-branch routing to Swiggy & Zomato storefronts. | Dynamic modal asking user location, linking to closest store URL. |
| **Data Integrity** | Real-time offline fallback; zero broken pages if remote API sleeps. | Promise.race timeout (4s) + static JSON fallback (`/data`). |
| **Administration** | Full CRUD for Menu, Branches, Hero Slider, CRM Leads, and Settings. | Tabbed SPA view switching, modal forms, LocalStorage + REST API sync. |
| **Deployment** | Universal compatibility on Windows, macOS, and Linux localhost. | Native Node.js (`server.js`) & Python 3 (`server.py`) scripts. |

---
*End of Documentation — The Red Box Web Application Architecture & Functional Specification (Page 2 of 2)*
