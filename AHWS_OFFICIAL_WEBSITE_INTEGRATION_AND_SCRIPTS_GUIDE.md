# ACADEMIC HEIGHTS WORLD SCHOOL (AHWS)
## Official Website Integration & Step-by-Step Scripts Guide

**Document Version:** 1.0  
**Last Updated:** December 19, 2026  
**Source Repository (`01_WEBSITE_SOURCE`):** `https://github.com/ayushahws-stack/ahws-WEBSITE-code-base-` (Commit: `5dcedac`)  
**Deploy Repository (`AHWS_Website_Click_And_Play v7`):** `https://github.com/ayushahws-stack/ahws_WEBSITE-` (Commit: `ca3ce9e`)  
**Staging Preview URL:** `https://ayushahws-stack.github.io/ahws_WEBSITE-/`  
**Official Production Domain:** `https://ahws.edu.in/`  

---

## 1. Purpose & Architecture Overview

This guide explains **how to integrate the React/Vite website with the official `ahws.edu.in` domain** and documents **every script, form connector, embed, and routing helper** one by one so any developer can configure, test, or migrate them without guesswork.

### How the Pieces Connect
1. **Source Code (`D:\ayush bansal\WEBSITE\01_WEBSITE_SOURCE`):** React 18 + Vite 5 SPA. Built with `npm run build` into `dist/`.
2. **Static Deploy Output (`D:\ayush bansal\WEBSITE\AHWS_Website_Click_And_Play v7`):** Contains the compiled `dist/` bundle served at `https://ayushahws-stack.github.io/ahws_WEBSITE-/`.
3. **Official Domain (`https://ahws.edu.in/`):** Hosts legacy/official backend assets used directly by the React site:
   - Official PHP Registration & Payment Form: `https://ahws.edu.in/old/ahwsedu-registation.php`
   - Official Book Vendors List PDF: `https://ahws.edu.in/newsite/wp-content/uploads/2026/12/book-vendors-list-2026.pdf`
   - Official media/brand assets (`AHWS-logo.png`, `360-Pro-App` media, campus hero video) hosted under `https://ahws.edu.in/newsite/wp-content/uploads/2026/12/`
4. **360° Virtual Tour:** Hosted externally at `https://ahwschool.dharamgraphics.in/`.
5. **Google Forms Backend (`src/utils/googleForm.js`):** 4 Google Forms connected to Google Sheets receive live submissions from 6 UI placements alongside WhatsApp (`https://wa.me/918860455000`).

---

## 2. Script-by-Script Connection Guide (One by One)

### Script 1: Google Forms Submission Bridge (`src/utils/googleForm.js`)

**File:** `src/utils/googleForm.js`  
**Transport Method:** `postToGoogleForm(actionUrl, fields)` serializes fields with `window.URLSearchParams` and sends a `POST` request with `mode: 'no-cors'`, `keepalive: true`, and `Content-Type: application/x-www-form-urlencoded;charset=UTF-8`.  
**Why `keepalive: true` + `URLSearchParams`:** Ensures the HTTP request completes even when the form simultaneously opens a `https://wa.me/918860455000?text=...` WhatsApp tab.

#### Step-by-Step Connection for Each of the 4 Google Forms

1. **Form 1A: Quick Enquiry (`submitQuickEnquiryToGoogleForm`)**
   - **Used by:** `src/components/QuickEnquiryForm.jsx` (rendered in `Home.jsx`, `FloatingEnquiry.jsx`, and `ContactUs.jsx`).
   - **Action URL:** `https://docs.google.com/forms/d/e/1FAIpQLScYtYi7u4514bdjnOAeMogiViWIqFQFkjgtpUoiY8sqtT13XQ/formResponse`
   - **Field Mapping:**
     - `entry.1746095564` -> `parentName`
     - `entry.1028556660` -> `childName`
     - `entry.185158280` -> `phone`
     - `entry.1188368035` -> `QUICK_ENQUIRY_CLASS_MAP[studentClass] || studentClass` (`'Balvatika 1'` -> `'Balvatika1'`, `'Balvatika 2'` -> `'Balvatika2'`)

2. **Form 1B: Schedule Your Tour (`submitScheduleTourToGoogleForm`)**
   - **Used by:** `src/components/CampusVisitCTA.jsx` (triggered from Header topbar, nav **Book a Campus Visit** button, or URL `?schedule-tour=1` / `#schedule-tour`).
   - **Action URL:** `https://docs.google.com/forms/d/e/1FAIpQLSeTolmJY5N7k-SrrLs5GbD1B4tOXft20yzgs2PUcj3yddCRxw/formResponse`
   - **Field Mapping:**
     - `entry.1140626624` -> `parentName`
     - `entry.622707565` -> `childName`
     - `entry.603687389` -> `phone`
     - `entry.695143273` -> `SCHEDULE_TOUR_CLASS_MAP[childGrade] || childGrade` (`'Balvatika 1'` -> `'Balvatikja 1'`, `'Balvatika 2'` -> `'Balvatikja 2'` matching the Google Form option spelling)
     - `entry.1414888531_year`, `entry.1414888531_month`, `entry.1414888531_day` -> split from `visitDate` (`YYYY-MM-DD`)

3. **Form 1C: Careers Apply Now (`submitCareerApplicationToGoogleForm`)**
   - **Used by:** `src/pages/Careers.jsx`.
   - **Action URL:** `https://docs.google.com/forms/d/e/1FAIpQLSevt7PPfq78IPts5D3tClZg80xHxwc_o55FSiiLuHJce0IqBQ/formResponse`
   - **Field Mapping:**
     - `entry.104352151` -> `fullName`
     - `entry.1488686513` -> `email`
     - `entry.542028780` -> `phone`
     - `entry.1304400685` -> `position`
     - `entry.1490396228` -> `coverLetter` (fallback `'N/A'` because field is required in Google Form)
     - `entry.775873907` -> `resumeLink` (fallback `'Not Provided'`)

4. **Form 1D: Alumni Network (`submitAlumniToGoogleForm`)**
   - **Used by:** `src/pages/Alumni.jsx`.
   - **Action URL:** `https://docs.google.com/forms/d/e/1FAIpQLSdDFnMQujxb2lcnBGjM6kHClIq7oUdrTeF_FdYjBPtUwE1__Q/formResponse`
   - **Field Mapping:**
     - `entry.429796437` -> `fullName`
     - `entry.1983886470` -> `contactNumber`
     - `entry.955159003` -> `email`
     - `entry.1298073297` -> `passingYear`
     - `entry.939207408` -> `occupation`
     - `entry.44487655` -> `currentAddress`

#### How to Reconnect or Swap a Google Form
1. Open the target Google Form in edit mode -> **Settings -> Responses**:
   - Turn **OFF** `Limit to 1 response` and any organization-only restriction (`Restrict to users in ...`) so unauthenticated public website visitors can submit.
   - Set **Collect email addresses** to `Do not collect` unless explicitly mapped.
2. Open the live `/viewform` URL, inspect the HTML or use **Get pre-filled link** to copy the exact `entry.<digits>` IDs and exact dropdown option strings.
3. Update the `*_FORM_ACTION` constant (must end in `/formResponse`, not `/viewform`) and field keys in `src/utils/googleForm.js`.
4. Ensure `https://docs.google.com` remains whitelisted in `index.html` `Content-Security-Policy` (`connect-src` and `form-action`).

---

### Script 2: Shared Class Dropdown Constants (`src/constants/classes.js`)

**File:** `src/constants/classes.js`  
**Exports:** `CLASS_OPTIONS` (`['Balvatika 1', 'Balvatika 2', 'Class 1', ..., 'Class 12']`).  
**Connected Components:** `QuickEnquiryForm.jsx` and `CampusVisitCTA.jsx`.  
**How to Update:** Edit `CLASS_OPTIONS` in one place; every Quick Enquiry and Schedule Your Tour dropdown across the site updates automatically. Note that if you add or rename a class option, also verify `QUICK_ENQUIRY_CLASS_MAP` and `SCHEDULE_TOUR_CLASS_MAP` in `src/utils/googleForm.js` match the exact option text in Google Forms.

---

### Script 3: Official PHP Registration & Payment Integration (`src/pages/Admission.jsx`)

**File:** `src/pages/Admission.jsx`  
**Endpoint:** `https://ahws.edu.in/old/ahwsedu-registation.php`  
**How It Works:**
1. `/admission#registration-form` renders `<iframe src="https://ahws.edu.in/old/ahwsedu-registation.php" ... />` alongside an **Open in Full Page** link (`target="_blank"`).
2. All student data collection, photo/signature uploads, registration number generation, and payment gateway processing are handled directly by the official PHP backend at `ahws.edu.in/old/ahwsedu-registation.php`.
3. **Required Security Header:** `index.html` CSP `frame-src` and `form-action` include `https://ahws.edu.in` and `https://www.ahws.edu.in`, and the PHP server must not send `X-Frame-Options: DENY`.
4. **Archived Custom Form:** The standalone React registration form is preserved at `D:\ayush bansal\WEBSITE\_ARCHIVE\RegistrationForm.backup.jsx` if a native React frontend is needed later.

---

### Script 4: 360° Virtual Tour Embed & Scroll-Lock (`Home.jsx`, `Infrastructure.jsx`, `Header.jsx`)

**External URL:** `https://ahwschool.dharamgraphics.in/`  
**Connected Files:**
1. `src/components/Header.jsx`: Added `{ label: 'LAUNCH 360° VIRTUAL TOUR ↗', to: 'https://ahwschool.dharamgraphics.in/' }` at the top of the **OUR CAMPUS** dropdown.
2. `src/pages/Home.jsx` and `src/pages/Infrastructure.jsx`: Embeds the tour inside an interactive container with a click-to-unlock scroll overlay (`pointer-events` / interaction state) and fixed responsive height so mouse-wheel scrolling over the page does not get trapped inside the 360° canvas or create whitespace gaps underneath.
3. **Required Security Header:** `index.html` CSP `frame-src` includes `https://ahwschool.dharamgraphics.in`.

---

### Script 5: SPA Routing & GitHub Pages / Official Server Integration (`vite.config.js`, `src/App.jsx`, `public/404.html`, `index.html`)

Currently, the site is configured for subdirectory hosting at `https://ayushahws-stack.github.io/ahws_WEBSITE-/`:
- `vite.config.js`: `base: '/ahws_WEBSITE-/'`
- `src/App.jsx`: `<BrowserRouter basename="/ahws_WEBSITE-/">`
- `public/404.html`: `var pathSegmentsToKeep = 1;` redirects deep links (e.g. `/ahws_WEBSITE-/admission-criteria`) to `/?/admission-criteria` on GitHub Pages.
- `index.html` (lines 98-111): Inline script decodes `window.location.search` back into clean browser history via `window.history.replaceState`.

#### How to Deploy on the Official Domain (`https://ahws.edu.in/`)

**Option A: Host at Root (`https://ahws.edu.in/`)**
1. In `vite.config.js`, change `base: '/ahws_WEBSITE-/'` to `base: '/'`.
2. In `src/App.jsx`, change `<BrowserRouter basename="/ahws_WEBSITE-/">` to `<BrowserRouter>`.
3. Update canonical, `og:url`, `og:image`, and JSON-LD URLs in `index.html`, `src/components/SEO.jsx`, `public/sitemap.xml`, and `public/llms.txt` to `https://ahws.edu.in/`.
4. Run `npm run build` and upload the contents of `dist/` to `public_html/`.
5. Add an Apache `.htaccess` file in `public_html/` so direct route refreshes (`/admission-criteria`, `/privacy-policy`, etc.) serve `index.html`:
   ```apache
   <IfModule mod_rewrite.c>
     RewriteEngine On
     RewriteBase /
     RewriteRule ^index\.html$ - [L]
     RewriteCond %{REQUEST_FILENAME} !-f
     RewriteCond %{REQUEST_FILENAME} !-d
     RewriteRule . /index.html [L]
   </IfModule>
   ```

**Option B: Host in Subdirectory (`https://ahws.edu.in/newsite/`)**
1. In `vite.config.js`, set `base: '/newsite/'`.
2. In `src/App.jsx`, set `<BrowserRouter basename="/newsite/">`.
3. In `public/404.html`, keep `var pathSegmentsToKeep = 1;` (for 1 path segment `/newsite`).
4. Run `npm run build` and upload `dist/` to `public_html/newsite/` with `RewriteBase /newsite/` and `RewriteRule . /newsite/index.html [L]` in `public_html/newsite/.htaccess`.

---

### Script 6: Content Security Policy (CSP), Schema.org JSON-LD & Dynamic SEO (`index.html`, `src/components/SEO.jsx`, `public/sitemap.xml`, `public/robots.txt`, `public/llms.txt`)

1. **CSP (`index.html` line 18):** Controls permitted origins for `script-src`, `style-src`, `font-src`, `img-src`, `media-src`, `frame-src`, `connect-src`, and `form-action`. Whenever you add a new external embed (iframe), video host, or form endpoint, add its origin to the corresponding CSP directive in `index.html`.
2. **JSON-LD (`index.html` lines 34-97):** Embeds `School` / `EducationalOrganization` / `LocalBusiness` structured data (CBSE Affiliation `2730105`, address, geo-coordinates `28.694542, 77.146475`, social profiles).
3. **Dynamic Meta Tags (`src/components/SEO.jsx`):** Uses `react-helmet-async` to set per-route `<title>`, `<meta name="description">`, canonical link, and Open Graph tags.

---

### Script 7: Global UI & Navigation Scripts (`src/App.jsx`, `Header.jsx`, `WhatsAppWidget.jsx`, `FloatingEnquiry.jsx`, `GlobalImageLightbox.jsx`, `Popup.jsx`)

All global overlays are mounted once inside `src/App.jsx`:
- `ScrollToTop`: Scrolls to top on route change (or target `#hash` anchor).
- `Header.jsx`: Topbar (`tel:+918860455000`, `mailto:info@ahws.edu.in`, **Schedule Your Tour** modal trigger, **REGISTRATION OPEN** badge, `360° APP LOGIN` -> `https://ah5000.skeducations.com/`), primary navigation (**ADMISSION** -> `/admission-criteria`), and smooth gliding dropdown menus.
- `FloatingEnquiry.jsx`: Sticky side trigger opening `QuickEnquiryForm.jsx` modal across all pages.
- `WhatsAppWidget.jsx`: Floating bottom-left WhatsApp direct chat button (`https://wa.me/918860455000`).
- `BackToTop.jsx`: Scroll-to-top button.
- `GlobalImageLightbox.jsx`: Fullscreen modal viewer for gallery and campus photos with keyboard navigation.

---

### Script 8: Build, Lint & Deployment Pipeline (`package.json`, `.github/workflows/deploy.yml`)

1. **Local Quality Check & Build (run inside `D:\ayush bansal\WEBSITE\01_WEBSITE_SOURCE`):**
   ```powershell
   npm run lint
   npm run build
   ```
   - `npm run lint` runs ESLint (`eslint src --max-warnings 0`).
   - `npm run build` runs Vite (`vite build`) with Terser minification (`drop_console: true`, `drop_debugger: true`) and outputs `dist/`.
2. **Sync to GitHub Pages Deploy Repo (`D:\ayush bansal\WEBSITE\AHWS_Website_Click_And_Play v7`):**
   - Copy the contents of `01_WEBSITE_SOURCE/dist/` to `AHWS_Website_Click_And_Play v7/`, commit, and push `main` to `https://github.com/ayushahws-stack/ahws_WEBSITE-.git`.
   - GitHub Pages automatically deploys `main` to `https://ayushahws-stack.github.io/ahws_WEBSITE-/`.
3. **CI/CD Workflow (`.github/workflows/deploy.yml`):**
   - Runs `npm ci`, `npm run lint`, and `npm run build` on every push or pull request to `main` in `ahws-WEBSITE-code-base-`.
