# Pola Vida Website — Project Handover Manual

## 1. Project Overview
This repository contains the complete, production-ready frontend website for **Pola Vida** (Tantra, Healing & Transformation).
The project delivers **29 complete pages** with a dual-design toggle allowing instant switching between:
- **Design Version A (Faithful)**: Approved classical design structure with light headers, distinct warm container panels, and balanced layout hierarchy.
- **Design Version B (Immersive)**: Editorial layout featuring full-bleed hero visuals, transparent sticky navigation, deep burgundy backgrounds, and immersive aesthetic treatments.

The user's design preference is automatically persisted across navigation and page reloads via localStorage and URL parameter synchronization (`?v=a` / `?v=b`).

---

## 2. Directory Structure

```
Pola-Vida-Website-Handover-Updated/
│
├── index.html                   # Homepage (Dual Design, Video Slider)
├── about.html                   # About Pola Vida
├── tantra-for-all.html          # Core Tantra Philosophy
├── for-women.html               # Tantra for Women
├── for-men.html                 # Tantra for Men
├── for-couples.html             # Tantra for Couples
├── private-retreats.html        # Private Retreats & Coaching
├── tantra-coaching.html         # Somatic Coaching
├── retreats.html                # Retreats & Workshops Overview (Autoplay Retreat Video)
├── retreat.html                 # Single Retreat Detail Page
├── training.html                # Practitioner Training Journey (Modules 1-5 in Single Row)
├── events.html                  # Event Calendar & Schedule
├── shop.html                    # Courses, E-books & Audio (Sacred Geometry layered behind buttons)
├── product.html                 # Single Product Detail
├── courses.html                 # Online Video Courses Overview (Sacred Geometry layered behind buttons)
├── course.html                  # Single Course Syllabus
├── lesson.html                  # Online Course Video Player & Resources
├── testimonials.html            # Client Stories & Testimonials
├── contact.html                 # Contact & Inquiries Form
├── booking.html                 # Session Booking Flow
├── cart.html                    # Shopping Cart
├── checkout.html                # Checkout Experience
├── order-confirmed.html         # Order Confirmation & Next Steps
├── account.html                 # Member Dashboard
├── login.html                   # Account Login & Password Reset
├── privacy.html                 # Privacy Policy
├── terms.html                   # Terms & Conditions
├── imprint.html                 # Legal Notice / Imprint
├── 404.html                     # Custom 404 Error Page
│
├── assets/
│   ├── css/
│   │   └── style.css            # Consolidated stylesheet for Design A & Design B
│   ├── js/
│   │   └── main.js              # Core UI interactions, theme switcher, modal & cart logic
│   ├── img/                     # 126 photography, artwork, mandalas, and WebP icons
│   ├── video/                   # 4 MP4 video assets including background retreat video & testimonials
│   └── fonts/                   # Font documentation (fonts are embedded self-contained)
│
├── favicon.svg                  # Brand favicon (Vector SVG)
├── favicon.png                  # Brand favicon (High-resolution PNG)
├── favicon.ico                  # Brand favicon (Multi-resolution ICO)
├── robots.txt                   # Search crawler directives (noindex for staging)
├── netlify.toml                 # Static hosting configuration and cache headers
└── README.md                    # This handover document
```

---

## 3. Technologies & Frameworks
- **Zero-Dependency Architecture**: Pure HTML5, modern CSS3 (Custom Properties, Flexbox, Grid), and Vanilla JavaScript (ES6+).
- **Self-Contained Fonts**: Cormorant Garamond font assets are embedded as base64 within CSS; Jost is loaded via clean system fallbacks, requiring no third-party CDNs.
- **Embedded SVG Sprites**: UI icons and sacred geometry (Mandala & Sri Yantra symbols) are packaged directly within the markup for instant rendering with zero network latency.
- **Modern Media Standards**: Optimized WebP imagery with high-density srcset resolution fallbacks, and compressed H.264 MP4 videos.

---

## 4. How to Run the Website Locally

### Option 1: Direct File Access (No Server Required)
Simply double-click `index.html` or open any HTML file directly in any modern browser (Chrome, Safari, Firefox, Edge). All assets use relative paths.

### Option 2: Local HTTP Server (Recommended)
If using a local development server:

- **Using Python 3**:
  ```bash
  python -m http.server 8000
  ```
  Then open `http://localhost:8000` in your web browser.

- **Using Node.js (`npx serve`)**:
  ```bash
  npx serve .
  ```

- **Using VS Code Live Server**:
  Right-click `index.html` and choose **"Open with Live Server"**.

---

## 5. Deployment Guide
The website is 100% static and ready to deploy to any static hosting service:
- **Netlify**: Drag and drop the root folder into the Netlify Dashboard (or link repository). A `netlify.toml` file is already included.
- **Vercel / Cloudflare Pages / GitHub Pages**: Deploy directly without any build commands (`Build command: none`, `Output directory: .`).
- **Traditional Hosting (cPanel / Apache / Nginx)**: Upload all files directly to `public_html` or web root directory.

---

## 6. Key Features & Implementation Notes
1. **Interactive Design Switcher**:
   - Switch between **Design A** and **Design B** using the floating toggle button on the bottom corner of every page.
2. **Audio & Video Integration**:
   - Background video in Retreats (`assets/video/pola_vida_video.mp4`) features clean loop autoplay with zero overlay click interference.
   - Homepage video carousel includes the updated 1-minute client video testimonial (`assets/video/testimonial-1.mp4`).
3. **Cart & Booking Mock Flow**:
   - The cart (`cart.html`) and checkout flow preserve items in `localStorage` for complete prototype demonstrations.
4. **Maintenance**:
   - To update content, edit the text directly in the respective HTML file.
   - Global styling rules, colors, and typography variables can be updated in `assets/css/style.css`.

---

## 7. Engineering Changelog & Implementation Plans (I-M-E-T)

### Version 1.0 — Design Version C (Approved) Architecture & Integration
- **I (Input)**: Designer review notes, requirements for third design variant `[data-skin="c"]`.
- **M (Mission)**: Introduce Design Version C (Approved) across 29 HTML pages, configure 3-way toggle switcher (A Faithful, B Immersive, C Approved), implement customized hero layouts, module grids, and visual treatments.
- **E (Execute)**: Updated `assets/css/style.css`, `assets/js/main.js`, and all 29 HTML pages to integrate `[data-skin="c"]` and switcher.
- **T (Testing)**: Validated skin toggle persistence via URL query parameter `?v=c` and `localStorage`, verified desktop layouts.

### Version 2.0 — Task 1: Homepage Header & Nav Menu Fix in Design C
- **I (Input)**:
  - User report and screenshots: `media_1795152932216_33970637.png` (Image 1: Courses page in Design C) and `media_1795152932216_eb5fa6eb.png` (Image 2: Broken homepage header after clicking logo).
  - Source files: `assets/css/style.css`, `assets/js/main.js`, `index.html`, `courses.html`.
- **M (Mission)**:
  1. Resolve scroll persistence and premature header `.scrolled` state: When navigating from `courses.html` to `index.html` via the brand logo, guarantee instantaneous reset to `(0, 0)` top scroll, rendering the transparent hero header.
  2. Harmonize scrolled header styles in Design B and C: Fix the sticky header transition so when `window.scrollY` advances past the announcement bar and hero threshold, the solid header has proper height, vertical centering, background opacity, and clean text contrast without clipping or overlapping the hero content.
  3. Fix desktop nav wrap: Prevent `.hdr` flex items from breaking or wrapping between 1180px and 1300px by optimizing nav padding, font sizes, and gap.
  4. Dynamic `--hh` calculation: Ensure `--hh` updates on resize and scroll transitions so `main` negative margin matches exact rendered header dimensions.
- **E (Execute)**:
  - In `assets/js/main.js`: Attach explicit logo click handlers and scroll restoration reset to force `window.scrollTo(0, 0)` on brand logo navigation. Adjust `onScroll()` threshold to trigger after the announcement bar is passed (`> 38px`), ensuring header never enters scrolled state while the top bar is still partially visible.
  - In `assets/css/style.css`: Ensure `.site-header.scrolled` in Design B & C provides a complete, polished solid background container enclosing all nav items with proper vertical padding (`padding: 14px 0`), preventing any elements from hanging out or overlapping hero backgrounds. Ensure contrast rules for `.nav > a`, `.logo`, and `.dd > button` are strictly enforced.
- **T (Testing)**:
  - Headless Chrome CDP verification: Navigate `courses.html?v=c` -> scroll 300px -> click `.logo` -> verify `index.html?v=c` renders at `scrollY: 0` with transparent header, gold logo, and cream nav text.
  - Test scroll positions at 0px, 20px, 40px, 100px, 300px across viewports 1200px, 1280px, 1440px.
  - Capture verification screenshots and verify pixel colors.

### Version 3.0 — Task 2: Mobile Responsiveness Across All 3 Designs (A, B, C)
- **I (Input)**: Mobile viewports (375px, 390px, 414px, 768px, 1024px) across Design A (Faithful), Design B (Immersive), and Design C (Approved).
- **M (Mission)**: Full audit and remediation of mobile responsiveness:
  1. Header & Mobile Menu: Logo size, hamburger menu button, `.mobile-panel` drawer slide-in, language switcher, and cart counters.
  2. Hero & Typography: Ensure headings clamp cleanly without overflowing small screens, button rows wrap nicely, and hero photos maintain proper aspect ratios.
  3. Bento Grids & Cards: Fix grid columns, date callouts, and training module rows to stack gracefully on mobile.
  4. Floating Design Switcher: Ensure the floating switcher (`.skin-switch`) is compact, usable, and non-blocking on small mobile screens.
- **E (Execute)**: Update `assets/css/style.css` and `assets/js/main.js` with responsive layout rules and touch handling.
- **T (Testing)**: Headless Chrome CDP tests across 375px, 414px, 768px for all 3 designs (`?v=a`, `?v=b`, `?v=c`), capturing full-page screenshots to verify layout integrity.

### Version 4.0 — Mobile Drawer Navigation Polish & Contrast Optimization
- **I (Input)**: Visual review of mobile drawer snapshot (`/tmp/mobile_index_open_c.png`) at 375px device metrics.
- **M (Mission)**:
  1. Header background when mobile menu is active: When `body.menu-open` is engaged at `scrollY == 0`, `.site-header` must transition to solid cream (`var(--cream)`) with `1px solid var(--sand)` border, providing a crisp solid background for the dark wine menu toggle, user icon, and cart icon.
  2. Mobile drawer primary CTA contrast: Ensure `.mobile-panel .btn.btn-primary` renders with cream text (`#FAF3EC`), terracotta background (`#A9492F`), and centered alignment.
  3. Floating skin switcher visibility during menu interaction: Hide `.skin-switch` when `body.menu-open` is active (`display: none !important`) so the design toggle never obstructs navigation links or touch gestures.
- **E (Execute)**:
  - Update `assets/css/style.css` to add `:not(.menu-open)` guard on transparent hero header rules.
  - Apply high-contrast typography and button styles to `.mobile-panel .btn`.
  - Add `body.menu-open .skin-switch { display: none !important; }`.
- **T (Testing)**:
  - Re-run headless Chrome CDP mobile test suite across Designs A, B, and C.
  - Capture new screenshots of closed and open menu states to verify high contrast and seamless visual flow.
