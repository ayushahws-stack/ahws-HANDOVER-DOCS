# ACADEMIC HEIGHTS WORLD SCHOOL (AHWS)
## Master Developer Implementation Plan & Technical Execution Roadmap
**Document Version:** 7.0 (Final Delivery & December 2026 Sync)  
**Target Audience:** Front-End Developers, Full-Stack Engineers, WordPress / CMS Implementers, DevOps  
**Last Updated:** December 19, 2026  
**Target Academic Session:** 2027-28  
**CBSE Affiliation No:** 2730105 | **School Code:** 85200  

---

## 1. Executive Summary & System Architecture

This **Developer Implementation Plan** provides an exhaustive technical reference for developers maintaining, extending, or recreating the Academic Heights World School (AHWS) web ecosystem.

### Current Production Tech Stack
- **Framework:** React 18 with Vite high-performance bundler.
- **Routing:** `react-router-dom` v6 (`BrowserRouter` with `404.html` SPA redirect fallback for GitHub Pages and static hosts).
- **SEO & Meta Management:** `react-helmet-async` for route-level titles, meta descriptions, canonical URLs, and OpenGraph schemas.
- **Design System & Styling:** Modular CSS with CSS Custom Properties (`:root`), strict geometric button radii (`6px` / `8px`), zero pill buttons, zero AI gradients.
  - `--primary: #1B2A4A` (Deep Navy)
  - `--secondary: #D4AF37` (Warm Academic Gold)
  - `--text-dark: #0F172A` (Slate Dark)
  - `--background-light: #F8FAFC` (Off-white Neutral)
- **Deployment Environments:**
  - **Source Codebase:** [GitHub: ahws-WEBSITE-code-base-](https://github.com/ayushahws-stack/ahws-WEBSITE-code-base-) (Commit: `89e799b`)
  - **Deploy Repository:** [GitHub: ahws_WEBSITE-](https://github.com/ayushahws-stack/ahws_WEBSITE-) (Commit: `1aed7eb`)
  - **Integration & Scripts Guide:** See `AHWS_OFFICIAL_WEBSITE_INTEGRATION_AND_SCRIPTS_GUIDE.md` for step-by-step instructions on connecting `src/utils/googleForm.js`, `Admission.jsx` (`ahwsedu-registation.php`), `https://ahwschool.dharamgraphics.in/`, SPA routing (`404.html` / `.htaccess`), and `ahws.edu.in` domain cutover.
  - **Automated CI/CD:** GitHub Actions automated shallow-clone deployment (`.github/workflows/deploy.yml` with `fetch-depth: 1`)
  - **Live Preview URL:** [https://ayushahws-stack.github.io/ahws_WEBSITE-/](https://ayushahws-stack.github.io/ahws_WEBSITE-/)

---

## 2. Local Setup & Production Deployment Workflow

### 1. Repository Setup & Dependencies
```bash
# Clone the source repository
git clone https://github.com/ayushahws-stack/ahws-WEBSITE-code-base-.git
cd ahws-WEBSITE-code-base-

# Install node dependencies
npm install

# Start local development server (runs at http://localhost:5173)
npm run dev
```

### 2. Production Build & Deployment Pipeline
```powershell
# 1. Build production static bundle
cd "D:\ayush bansal\WEBSITE\01_WEBSITE_SOURCE"
npm run build

# 2. Copy compiled assets to deploy folder
Copy-Item -Path "dist\*" -Destination "D:\ayush bansal\WEBSITE\AHWS_Website_Click_And_Play v7\" -Recurse -Force

# 3. Commit and push source repo
git add .
git commit -m "feat: [Feature description]"
git push origin main

# 4. Commit and push live deploy repo
cd "D:\ayush bansal\WEBSITE\AHWS_Website_Click_And_Play v7"
git add .
git commit -m "chore(dist): deploy latest production release"
git push origin main
```

---

## 3. Production Milestones & Implementation Status

### Milestone 1.1: Interactive Forms & Lead Dispatch [COMPLETED]
- **Status:** 100% IMPLEMENTED.
- **Features:**
  - Quick Enquiry popup modal (`Popup.jsx`) and Floating Enquiry drawer (`FloatingEnquiry.jsx`).
  - Admission application form (`Admission.jsx`) and Contact form (`ContactUs.jsx`).
  - Inline validation on name, 10-digit mobile number, email, and grade selection.
  - Active submission states with loading indicator and disabled button lock.
  - Encouraging visual success banners and immediate WhatsApp direct routing option (`https://wa.me/918860455000`).

### Milestone 1.2: Educational Blog & Parent Resource Hub [COMPLETED]
- **Status:** 100% IMPLEMENTED.
- **Features:**
  - Full article reader modal (`Blog.jsx`) displaying complete long-form parent guides.
  - Dynamic category filtering (All, Parenting, Learning, CBSE & NEP, Wellness).
  - Instant live keyword search bar.
  - Pagination (3 articles per page) with accessible page navigation.
  - Zero dead "Read More" links; every card opens the dedicated reading modal with estimated reading times and author attribution.

### Milestone 1.3: All 7 Parent Video Testimonials [COMPLETED]
- **Status:** 100% IMPLEMENTED.
- **Features:**
  - Replaced all placeholder video cards with 7 authentic parent YouTube Shorts links:
    1. `l4U246_1EXg` (Nurturing Environment & Foundational Growth, 0:28)
    2. `bE4JHoZbJl0` (Confidence & Communication in Early Years, 0:34)
    3. `Cl6OWcZ0phc` (Holistic Academic & Co-Curricular Balance, 0:35)
    4. `vCmW2C53S8s` (Care, Safety & Faculty Dedication, 0:23)
    5. `mqET9cpzXFo` (Transformative Learning Experience, 0:30)
    6. `RZt2xw9BJW0` (Student Growth, Values & Mentorship, 0:44)
    7. `38Sh-4oAPl8` (Comprehensive Development & Community, 0:51)
  - Layout: 3+3+1 centered grid structure across viewports.
  - Dedicated 9:16 vertical video player modal with responsive iframe embed and YouTube HQ poster thumbnail fallbacks (`https://img.youtube.com/vi/{id}/hqdefault.jpg`).

### Milestone 1.4: Legal Compliance Pages [COMPLETED]
- **Status:** 100% IMPLEMENTED.
- **Features:**
  - Standalone Privacy Policy (`/privacy-policy`) detailing pupil records, online admissions processing, cookies, and grievance contact.
  - Standalone Terms and Conditions (`/terms-and-conditions`) detailing admission rules, fee payment policies, code of conduct, and jurisdiction.
  - Registered in `App.jsx`, meta-tagged with canonical URLs in `SEO.jsx`, linked in `Footer.jsx`, and indexed in `sitemap.xml` and `llms.txt`.

### Milestone 1.5: Anti-Vibe Design System Enforcement [COMPLETED]
- **Status:** 100% IMPLEMENTED.
- **Standards:**
  - **Button Geometry:** Strictly 6px/8px radii (`--border-radius-sm: 6px; --border-radius-md: 8px`); 0 pill buttons.
  - **Color Harmony:** Deep Navy (`#1B2A4A`), Academic Gold (`#D4AF37`), Slate Dark (`#0F172A`); 0 purple/indigo gradients.
  - **Micro-Interactions:** Tactile active scale `transform: scale(0.97)` on buttons, transitions <= 300ms, and numeric data formatted with `tabular-nums`.
  - **Typography & Punctuation:** 0 emojis (replaced with vector SVGs), 0 em-dashes or en-dashes, 0 AI watermarks.
  - **Authentic Metrics:** Verified CBSE Affiliation #2730105, School Code #85200, 150+ CCTV, 100% pass rate, real Class XII toppers (*Utsav Jain*, *Darsh Sanoria*, *Harshad Mahor*).

---

## 4. Operational & Telemetry Roadmap for Receiving Team

### 4.1 Marketing Telemetry Activation (Meta Pixel & GA4)
Ensure your Meta Pixel and Google Analytics 4 (GA4) are active on the website to capture visitor traffic, ad attribution, and admission lead conversions:

**1. Inject into `<head>` (`index.html` or CMS Header Plugin):**
```html
<!-- Google Analytics 4 (GA4) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>

<!-- Meta Pixel Code -->
<script>
!function(f,b,e,v,n,t,s)
{if(f.fbq)return;n=f.fbq=function(){n.callMethod?
n.callMethod.apply(n,arguments):n.queue.push(arguments)};
if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
n.queue=[];t=b.createElement(e);t.async=!0;
t.src=v;s=b.getElementsByTagName(e)[0];
s.parentNode.insertBefore(t,s)}(window, document,'script',
'https://connect.facebook.net/en_US/fbevents.js');
fbq('init', 'YOUR_META_PIXEL_ID');
fbq('track', 'PageView');
</script>
```

**2. Conversion Event Triggers:**
- **WhatsApp Clicks:**  
  `gtag('event', 'click', { event_category: 'Contact', event_label: 'WhatsApp CTA' });`  
  `if (window.fbq) fbq('track', 'Contact');`
- **Enquiry / Admission Submission:**  
  `gtag('event', 'generate_lead', { event_category: 'Admission', event_label: 'Admission Enquiry' });`  
  `if (window.fbq) fbq('track', 'Lead');`
- **PDF Downloads:**  
  `gtag('event', 'file_download', { file_name: pdfUrl });`

### 4.2 Interactive 360° Virtual Campus Tour
- When 360° panoramic photographic assets become available from the school media team, replace the static teaser card in `src/pages/Infrastructure.jsx` with an interactive panoramic viewer (such as `pannellum-react` or `@photo-sphere-viewer/core`).

---

## 5. WordPress / CMS Rebuilding Reference

If recreating the AHWS site inside WordPress + Elementor Pro, follow this architectural mapping:

| React Feature | WordPress / Elementor Equivalent | Configuration Instructions |
| :--- | :--- | :--- |
| **Hero 2-Column Section** | Elementor 2-Column Flexbox | Left: Background Video/Shorts. Right: Quick Enquiry Form. |
| **Trust Strip** | Elementor Container | Navy background (`#1B2A4A`) with 5 stat blocks (`ahws-elementor.css`). |
| **7 Shorts Testimonials** | Custom Swiper / Grid Widget | 3+3+1 centered grid with lightbox popup for 9:16 Shorts embed. |
| **Verified Board Toppers** | Elementor Tabbed Content | Class XII Science/Commerce toppers with photos and percentages. |
| **TC Database Search** | TablePress / Ninja Tables | Searchable admission number and student name lookup table. |
| **Parent FAQ Accordion** | Elementor Toggle / Accordion | FAQ accordion with Rank Math FAQ Schema markup for rich snippets. |
| **Mandatory Disclosures** | Table Widget + Media Library | 30 PDF download links mapping to uploaded `/wp-content/uploads/` files. |
| **Legal Pages** | Standard WordPress Pages | `/privacy-policy` and `/terms-and-conditions` assigned to footer menu. |

---

## 6. Pre-Launch Quality Assurance Sign-Off

- [x] **24 Active Routes:** All pages load without 404s; clean URLs with SPA fallback.
- [x] **All 7 YouTube Shorts Testimonials:** Verified video IDs, durations, speakers, and responsive 9:16 modal.
- [x] **Anti-Vibe Design System:** 0 pill buttons, 0 purple gradients, 0 fake stats, 0 emojis, 0 em-dashes.
- [x] **Legal Compliance:** Standalone Privacy Policy and Terms & Conditions published and linked.
- [x] **Clickable Contact Touchpoints:** All phone, email, and WhatsApp links functional.
- [x] **Form Validation & Feedback:** Inline error messaging, loading state, and success notifications.
- [x] **Physical PDF Downloads:** All 30 CBSE documents mapped to physical assets.
- [x] **Session Year 2027-28:** Updated globally across titles, forms, notices, and metadata.
- [x] **Zero Build Errors:** `npm run build` compiles with 0 errors, 0 warnings.
- [x] **Git Repositories Synchronized:** Both source and deploy repositories committed and pushed to `main`.
