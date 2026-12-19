# ACADEMIC HEIGHTS WORLD SCHOOL (AHWS)
## Comprehensive Project Handover Index & Repository Guide
**Document Version:** 7.0 (Final Delivery & December 2026 Sync)  
**Handover & Audit Date:** December 19, 2026  
**Target Academic Session:** 2027-28  
**CBSE Affiliation No:** 2730105 | **School Code:** 85200  
**Project Repositories:**  
- **Source Codebase:** [GitHub: ahws-WEBSITE-code-base-](https://github.com/ayushahws-stack/ahws-WEBSITE-code-base-) (Commit: `89e799b`)  
- **Deploy / Live Repository:** [GitHub: ahws_WEBSITE-](https://github.com/ayushahws-stack/ahws_WEBSITE-) (Commit: `1aed7eb`)
- **CI/CD Deployment:** GitHub Actions shallow-clone workflow (`.github/workflows/deploy.yml` with `fetch-depth: 1`)  
- **Live Preview URL:** [https://ayushahws-stack.github.io/ahws_WEBSITE-/](https://ayushahws-stack.github.io/ahws_WEBSITE-/)  

---

## 1. Final Delivery Status (November 4, 2026)
All technical, visual, architectural, and legal requirements are 100% completed, verified, and deployed to production. Key implementations include:

1. **All 7 Authentic YouTube Shorts Parent Testimonials:**
   - 100% authentic parent video feedback integrated into `Home.jsx` with high-resolution poster thumbnails (`https://img.youtube.com/vi/{id}/hqdefault.jpg`), custom 9:16 vertical video player modal, and centered grid / responsive swiper layout:
     1. `https://youtube.com/shorts/l4U246_1EXg` (Nurturing Environment & Foundational Growth, 0:28)
     2. `https://youtube.com/shorts/bE4JHoZbJl0` (Confidence & Communication in Early Years, 0:34)
     3. `https://youtube.com/shorts/Cl6OWcZ0phc` (Holistic Academic & Co-Curricular Balance, 0:35)
     4. `https://youtube.com/shorts/vCmW2C53S8s` (Care, Safety & Faculty Dedication, 0:23)
     5. `https://youtube.com/shorts/mqET9cpzXFo` (Transformative Learning Experience, 0:30)
     6. `https://youtube.com/shorts/RZt2xw9BJW0` (Student Growth, Values & Mentorship, 0:44)
     7. `https://youtube.com/shorts/38Sh-4oAPl8` (Comprehensive Development & Community, 0:51)
2. **Anti-Vibe Design System Enforcement:**
   - **Architectural Button Geometry:** Strictly 6px/8px radii (`var(--border-radius-sm)` / `var(--border-radius-md)`); 100% elimination of pill-shaped buttons.
   - **School Color Integrity:** Primary Deep Navy (`#1B2A4A`), Secondary Warm Gold (`#D4AF37`), Light Gray Neutral (`#F8FAFC`), Slate Dark Neutral (`#0F172A`); 100% elimination of purple/indigo tech-startup gradients.
   - **Authentic Metrics & Facts:** Grounded solely on verified school records (CBSE Affiliation #2730105, School Code #85200, 150+ CCTV surveillance cameras, 6,000+ library books, 100% board pass rate, real Class XII toppers Utsav Jain, Darsh Sanoria, Harshad Mahor); zero fake reviews or inflated statistics.
   - **Zero Emojis:** All UI components use crisp, accessible vector inline SVGs.
   - **Zero Em-Dashes or En-Dashes:** Strict typographical hygiene with standard punctuation across all components and copy.
   - **No AI Watermarks:** 100% removal of "made with ai" tags or badges.
3. **Comprehensive Legal Compliance:**
   - Dedicated standalone **Privacy Policy** page (`/privacy-policy`) detailing student data privacy, admissions disclosures, cookie policy, and grievance officer contacts.
   - Dedicated standalone **Terms & Conditions** page (`/terms-and-conditions`) covering fee regulations, admission terms, code of conduct, and jurisdiction.
   - Both pages fully registered in `App.jsx`, meta-tagged in `SEO.jsx`, linked in `Footer.jsx`, and indexed in `sitemap.xml` and `llms.txt`.
4. **Interactive Reliability & Polish:**
   - All contact touchpoints (`tel:+918860455000`, `tel:01149402170`, `mailto:info@ahws.edu.in`, `https://wa.me/918860455000`) clickable.
   - Interactive forms include inline validation, clear error feedback, tactile loading states, and encouraging success banners.
   - Tactile button `:active` state (`transform: scale(0.97)`), transition curves under 300ms, and numeric data formatted with `font-variant-numeric: tabular-nums` following Emil Kowalski and Impeccable Design specifications.
5. **Session Year 2027-28 Global Rollout:**
   - Updated admissions session to 2027-28 across banners, page headers, enquiry forms, and SEO metadata.
6. **Physical Document Downloads:**
   - All 30 CBSE mandatory disclosure certificates, academic planners, and syllabi map directly to physical files in `public/documents/`.

7. **Mobile Viewport Optimization & Layout Hardening (November 4, 2026):**
   - **Announcement Ticker:** Removed polygon chevron on viewports <=640px, adjusted label and content padding, preventing text truncation or overlap.
   - **Photo Gallery:** Increased 2-column mobile grid auto-rows from 140px to 175px and deepened card overlay gradients (0.92 opacity) to eliminate title and badge collisions.
   - **Home SPROUT Bento Card:** Expanded hero flip-card to min-height 520px with relative flip-hint positioning, preventing text from colliding with the photo toggle button.
   - **Quick Admission Enquiry Modal:** Centered dialog cleanly via `top: 50%; left: 50%; transform: translate(-50%, -50%)` and added `max-height: 85vh; overflow-y: auto;`, resolving previous cutoff on mobile devices.
   - **Committee Tables:** Added `overflow-x: auto` and `min-width: 480px` container wrappers across all statutory committee tables.
   - **Curriculum SPROUT Cards & Blog:** Added 250px mobile min-height to curriculum cards and replaced lingering 25px/20px pill buttons with 6px architectural tokens.

### 1.1 December 19, 2026 Production Sync (`89e799b` / `1aed7eb`)
- **Admission Criteria & Official PHP Registration Form:** Added `/admission-criteria` (`AdmissionCriteria.jsx`) as the primary `/admission` nav entry (`Header.jsx`). Updated `/admission` (`Admission.jsx`) at `#registration-form` to embed the official PHP Registration Form (`https://ahws.edu.in/old/ahwsedu-registation.php`) with an **Open in Full Page** link; archived the custom React `RegistrationForm.jsx` to `D:\ayush bansal\WEBSITE\_ARCHIVE\RegistrationForm.backup.jsx`.
- **Google Forms Backend Integration (`src/utils/googleForm.js`):** Wired all 6 non-registration form placements to submit via `URLSearchParams` + `fetch(..., { mode: 'no-cors', keepalive: true })` alongside WhatsApp:
  - **Quick Enquiry (`QuickEnquiryForm.jsx`):** Unified across `Home.jsx`, `FloatingEnquiry.jsx`, and `ContactUs.jsx` (`1FAIpQLScYtYi7u4514bdjnOAeMogiViWIqFQFkjgtpUoiY8sqtT13XQ`, standardized `Balvatika 1`, `Balvatika 2`, `Class 1`-`Class 12`).
  - **Schedule Your Tour (`CampusVisitCTA.jsx`):** Triggered from topbar, nav CTA, and URL query/hash (`1FAIpQLSeTolmJY5N7k-SrrLs5GbD1B4tOXft20yzgs2PUcj3yddCRxw`).
  - **Careers Apply Now (`Careers.jsx`):** `1FAIpQLSevt7PPfq78IPts5D3tClZg80xHxwc_o55FSiiLuHJce0IqBQ`.
  - **Alumni Network (`Alumni.jsx`):** `1FAIpQLSdDFnMQujxb2lcnBGjM6kHClIq7oUdrTeF_FdYjBPtUwE1__Q` (School Name field removed).
- **360° Virtual Tour, Navigation & Content Updates:** Added `LAUNCH 360° VIRTUAL TOUR` (`https://ahwschool.dharamgraphics.in/`) in `Header.jsx` **Our Campus** dropdown above Infrastructure, added click-to-unlock scroll protection on embedded 360° iframes (`Home.jsx`, `Infrastructure.jsx`), moved **Book Vendors List** (`book-vendors-list-2026.pdf`) to `MandatoryDisclosure.jsx` and `Header.jsx` **About Us**, unified **Meet Our Wellness & Counselling Team** in `Wellbeing.jsx`, and updated textbook lists in `Curriculum.jsx`.
- **Verified Production Build:** `eslint src --max-warnings 0` (0 errors, 0 warnings) and `vite build` (`149 modules`, `2.49s`, `assets/index-D8q75Bhr.js`).
- **8-Pillar USP Wheel & PDF (`USPPillarsSection.jsx`):** Added interactive 8-pillar radial showcase with **Download USP PDF** (`AHWS-USPs-final.pdf`) to both `Home.jsx` (`#usp-pillars`) and `About.jsx` (`#about-usp-pillars`).

---

## 2. Directory Structure Overview

```
02_HANDOVER_DOCS/
│
├── README.md # Repository landing page with XML blueprint link & detailed Mermaid flowcharts
├── AHWS_REPOSITORIES_ARCHITECTURE_FLOWCHART.xml # Machine-readable XML map of Code, Deploy & Handover repos
├── 00_HANDOVER_INDEX.md # Master navigation dashboard & file catalog (this document)
├── AHWS_OFFICIAL_WEBSITE_INTEGRATION_AND_SCRIPTS_GUIDE.md # Step-by-step guide to connect all scripts & official ahws.edu.in domain
├── DEVELOPER_IMPLEMENTATION_PLAN.md # Master developer implementation plan & execution roadmap
├── AHWS_MASTER_WEBSITE_LINKS_DIRECTORY.md # Master directory of all 24 page routes, PDF links & portals
├── AHWS_PROJECT_COST_AND_TIME_ESTIMATION_GUIDE.md # Commercial cost estimation & time proposal guide
│
├── 01_EXECUTIVE_AND_AUDIT_REPORTS/ # Official compliance audits & verification reports
│ ├── AHWS_Codebase_Verification_Report.md # Markdown source with full technical citations
│ ├── AHWS_Website_Gap_Analysis.md # Markdown source of website gap analysis
│ ├── AHWS_PROJECT_HANDOFF_AND_CONTENT_ANALYSIS.md
│ ├── Project Handover Document.md
│ └── UI-UX-Audit-Report.md # UI/UX audit & design recommendations
│
├── 02_WORDPRESS_DEVELOPER_PACKAGE/ # Content extracts, schemas & CSS for CMS deployment
│ ├── WORDPRESS_RECREATION_BLUEPRINT.md # Master 1:1 WordPress website rebuilding blueprint
│ ├── AHWS_Page_Copy.md # Formatted raw text extract across all 24 pages
│ ├── AHWS_Site_Architecture_Guide.md # Permalinks, form field schemas & menu tree
│ ├── AHWS_Documents_Mapping.md # School disclosures & mandatory PDFs button mapping
│ ├── AHWS_WordPress_Setup_Guide.md # Step-by-step WordPress theme & plugin guide
│ ├── WordPress-Implementation-Guide.md # Technical CMS architecture documentation
│ ├── Website-Sitemap.md # Complete URL taxonomy & hierarchical site tree
│ └── CSS_STYLESHEETS/ # Production stylesheets & Elementor design guides
│ ├── ahws-elementor.css # Custom CSS rules for Elementor widgets
│ ├── ahws-standard.css # Global responsive typography & grid styling
│ ├── WordPress-Elementor-Guide.css # Elementor breakpoint & styling reference
│ └── WordPress-Standard-Guide.css # Core standard CSS reference rules
│
├── 03_SEO_AND_MARKETING_STRATEGY/ # Search engine optimization & content calendar
│ ├── AHWS_SEO_Implementation_Guide.md # On-page SEO architecture, JSON-LD & meta schemas
│ ├── AHWS_OffPage_SEO_Guide.docx # Off-page SEO & strategic backlink building plan
│ ├── AHWS_SEO_Keyword_Analysis_Report.md # Deep keyword competition, search volume & intent report
│ ├── AHWS_SEO_Report.md # Baseline search visibility audit & recommendations
│ ├── AHWS_Website_Sitemap_and_URL_Architecture.md # Complete 24-route XML/HTML sitemap & routing blueprint
│ ├── SEO_Optimization_Report.md # Technical SEO optimization benchmarks & resolution log
│ ├── AHWS_SEO_Keywords.xlsx # Primary local & competitive keyword dataset
│ ├── AHWS_SEO_Keywords_Ranked.xlsx # Prioritized high-intent ranked keywords
│ └── AHWS_365_Blog_Topics.csv # 365-day annual parent blog content calendar
│
├── 04_MEDIA_AND_DATA_ASSETS/ # Media archives, photo specs & data collection
│ ├── AHWS_Website_Image_Checklist.md # Markdown master image checklist & photography specs
│ ├── AHWS_Website_Image_Checklist_Latest.xls # Image dimensions, placement & photography checklist
│ ├── AHWS_Data_Collection_Guide.md # Asset collection protocol for school faculty
│ ├── AHWS_Data_Collection_Tracker.md # Audited master data collection status tracker (Markdown)
│ └── AHWS_Data_Collection_Tracker_V2.xlsx # Comprehensive data collection status tracker (Excel)
│
└── 07_ALL_WEBSITE_ASSETS/ # Uncompressed active media, document & SEO asset repository
    ├── README.md # Asset organization guide & developer instructions
    ├── documents/ # Active official school PDFs (30 active files)
    ├── logos/ # Official brand logos & application icons
    ├── images/ # Active authentic school photos (only used assets)
    └── seo_and_root_files/ # Production sitemap.xml, robots.txt, llms.txt, 404.html, favicons
```

---

## 3. Comprehensive Deliverable Catalog

### Category 1: Executive & Audit Reports (`01_EXECUTIVE_AND_AUDIT_REPORTS`)
*Intended for School Management, Principals, and Quality Assurance Auditors.*

| File Name | Format | Description & Role | Status |
| :--- | :--- | :--- | :---: |
| **`AHWS_Codebase_Verification_Report.md`** | Markdown | **Version 5.0 Technical Verification Report.** Exhaustive code citations for all 44 original points, 7 YouTube Shorts testimonials, anti-vibe design rules, legal routes, and 0-error build verification. | `DELIVERED` |
| **`AHWS_Codebase_Verification_Report.docx`** | DOCX | Formatted executive Word edition of the verification report. | `DELIVERED` |
| **`AHWS_Website_Gap_Analysis.md`** | Markdown | **Version 5.0 Gap Analysis.** Confirms 100% resolution of all items (44/44 baseline items + recent media and legal additions). | `DELIVERED` |
| **`v3_AHWS_Website_Gap_Analysis.docx`** | DOCX | Executive summary document tracking the audit trail from initial feedback to final sign-off. | `DELIVERED` |
| **`AHWS_PROJECT_HANDOFF_AND_CONTENT_ANALYSIS.md`** | Markdown | High-level synthesis of project milestones, content revisions, and structural decisions. | `DELIVERED` |
| **`Project Handover Document.md`** | Markdown | Technical developer handover document outlining build parameters, dependencies, and hosting. | `DELIVERED` |
| **`Review suggestions 240826.txt`** | Text | The baseline 44-point review suggestion document from school leadership (August 24, 2026). | `ARCHIVED` |
| **`UI-UX-Audit-Report.md`** | Markdown | Full UI/UX audit detailing typography, color contrast, responsive layout, and anti-vibe design rules. | `DELIVERED` |

---

### Category 2: WordPress Developer Package (`02_WORDPRESS_DEVELOPER_PACKAGE`)
*Intended for Full-Stack Developers and WordPress / CMS Implementers.*

| File Name | Format | Description & Role | Status |
| :--- | :--- | :--- | :---: |
| **`WORDPRESS_RECREATION_BLUEPRINT.md`** | Markdown | Complete 1:1 blueprint for rebuilding the website in WordPress / Elementor, including ACF field schemas and custom widgets. | `DELIVERED` |
| **`AHWS_Page_Copy.md`** | Markdown | Formatted plain text copy of all 24 pages with clean headings for instant copy-pasting into CMS blocks. | `DELIVERED` |
| **`AHWS_Site_Architecture_Guide.md`** | Markdown | Blueprint mapping all 24 clean permalinks, form field validation schemas, and Header/Footer navigation trees. | `DELIVERED` |
| **`AHWS_Documents_Mapping.md`** | Markdown | Lookup table mapping mandatory CBSE disclosures, academic calendars, fee schedules, and book lists to download buttons. | `DELIVERED` |
| **`AHWS_WordPress_Setup_Guide.md`** | Markdown | Recommended WordPress configuration including recommended plugins, caching settings, and security hardening. | `DELIVERED` |
| **`WordPress-Implementation-Guide.md`** | Markdown | Technical guide on replicating custom React components (interactive video modals, flip cards, accordion FAQs) in WordPress. | `DELIVERED` |
| **`Website-Sitemap.md`** | Markdown | Complete structural sitemap displaying page hierarchy, sub-pages, and anchor links across all 24 routes. | `DELIVERED` |
| **`CSS_STYLESHEETS/ahws-elementor.css`** | CSS | Custom CSS rules for Elementor widgets matching the React production styling. | `DELIVERED` |
| **`CSS_STYLESHEETS/ahws-standard.css`** | CSS | Standard CSS bundle containing AHWS color variables (`#1B2A4A`, `#D4AF37`), button radii (6px/8px), and responsive breakpoints. | `DELIVERED` |
| **`CSS_STYLESHEETS/WordPress-Elementor-Guide.css`** | CSS | Reference CSS styling rules for WordPress Elementor templates. | `DELIVERED` |
| **`CSS_STYLESHEETS/WordPress-Standard-Guide.css`** | CSS | Reference CSS styling rules for classic WordPress templates. | `DELIVERED` |

---

### Category 3: SEO & Marketing Strategy (`03_SEO_AND_MARKETING_STRATEGY`)
*Intended for Digital Marketing Agencies, SEO Specialists, and Content Writers.*

| File Name | Format | Description & Role | Status |
| :--- | :--- | :--- | :---: |
| **`AHWS_SEO_Implementation_Guide.md`** | Markdown | On-page technical SEO specifications including page titles, meta descriptions, canonical URLs, and JSON-LD schema blueprints. | `DELIVERED` |
| **`AHWS_OffPage_SEO_Guide.docx`** | DOCX | Strategic off-page link building, local citation directories, and school ranking strategies for Delhi NCR. | `DELIVERED` |
| **`AHWS_SEO_Keyword_Analysis_Report.md`** | Markdown | Analysis of competitive search queries, local intent for Pitampura/Rohini/North Delhi, and keyword difficulty scores. | `DELIVERED` |
| **`AHWS_SEO_Report.md`** | Markdown | Search visibility audit, indexation status, and Core Web Vitals benchmarks. | `DELIVERED` |
| **`AHWS_Website_Sitemap_and_URL_Architecture.md`** | Markdown | Authoritative 24-route XML/HTML sitemap specification, canonical registry, crawl frequency, and SPA routing blueprint. | `DELIVERED` |
| **`SEO_Optimization_Report.md`** | Markdown | Technical SEO audit, resolution log of on-page implementations, Schema.org fixes, and post-launch roadmap. | `DELIVERED` |
| **`AHWS_SEO_Keywords.xlsx`** | Excel | Structured dataset of 100+ keywords with monthly search volume and CPC estimates. | `DELIVERED` |
| **`AHWS_SEO_Keywords_Ranked.xlsx`** | Excel | Ranked target keywords prioritized by admission conversion intent. | `DELIVERED` |
| **`AHWS_365_Blog_Topics.csv`** | CSV | 365-day annual content calendar organized by date, educational theme, target audience, and target keywords. | `DELIVERED` |

---

### Category 4: Media & Data Assets (`04_MEDIA_AND_DATA_ASSETS`)
*Intended for Media Teams, Graphic Designers, and Content Administrators.*

| File Name | Format | Description & Role | Status |
| :--- | :--- | :--- | :---: |
| **`AHWS_Media_Assets.zip`** | ZIP (892.5 MB) | Master compressed media archive containing all high-resolution photos, school logos, background videos, and official CBSE PDFs. | `DELIVERED` |
| **`AHWS_Website_Image_Checklist.md`** | Markdown | Master visual asset checklist and photography specifications across all site sections, with 510+ authentic photos mapped. | `DELIVERED` |
| **`AHWS_Website_Image_Checklist_Latest.xls`** | Excel | Tracking matrix of all website image placements, required aspect ratios, and file names. | `DELIVERED` |
| **`AHWS_Data_Collection_Guide.md`** | Markdown | Faculty and media guide for gathering high-quality photography, testimonials, committee rosters, and regulatory documents. | `DELIVERED` |
| **`AHWS_Data_Collection_Tracker.md`** | Markdown | Audited master data collection status tracker covering all 41 items across video, image, copy, PDF, and form categories (100% completed). | `DELIVERED` |
| **`AHWS_Data_Collection_Tracker_V2.xlsx`** | Excel | Comprehensive administrative asset tracking spreadsheet. | `DELIVERED` |

---

### Category 5: Archive & Historical Drafts (`05_ARCHIVE_AND_HISTORICAL`)
*Intended for historical reference, development provenance, and version control audits.*

| File Name / Subdirectory | Format | Description & Role | Status |
| :--- | :--- | :--- | :---: |
| **`README.md`** | Markdown | Master archive catalog and resolution matrix detailing all historical milestones and final resolutions. | `DELIVERED` |
| **`ahps/AcademicHeights_Topics.md`** | Markdown | 10 foundational educational pillars from early research, annotated with modern JSX component mappings. | `ARCHIVED` |
| **`legacy_drafts/AHWS_Website_Gap_Analysis.md`** | Markdown | Audited baseline gap analysis comparing the August 24, 2026 review to production status with RESOLVED markers. | `ARCHIVED` |
| **`legacy_drafts/AHWS_Website_Gap_Analysis.docx`** | DOCX | Original August 2026 gap analysis document against 44-point review. | `ARCHIVED` |
| **`legacy_drafts/Handover-README.md`** | Markdown | Historical developer handover notes updated with final milestone resolutions. | `ARCHIVED` |
| **`legacy_drafts/Handover-README.txt`** | Text | Original handover readme text file updated with status resolution banner. | `ARCHIVED` |
| **`legacy_drafts/AHWS_SEO_Action_Plan.md`** | Markdown | Historical 30-day SEO action plan updated with 2027-28 targets and completed checklists. | `ARCHIVED` |
| **`legacy_drafts/AHWS_SEO_Action_Plan.doc`** | DOC | Original preliminary SEO marketing action plan. | `ARCHIVED` |
| **`legacy_drafts/Review suggestions 240826.docx` / `.pdf`** | DOCX / PDF | Original 44-point client review suggestions from school management (August 24, 2026). | `ARCHIVED` |
| **`legacy_drafts/ahws-custom-style-old.css`** | CSS | Legacy custom styles before centralized variable standardization. | `ARCHIVED` |
| **`legacy_drafts/extracted_ui_text.txt` / `extract_text.js`** | Text / JS | Early copy extraction dump and Node.js extraction script. | `ARCHIVED` |
| **`legacy_drafts/AHWS_Website_Image_Checklist*.xls`** | Excel | Historical image checklists and team photo assignments. | `ARCHIVED` |

---

### Category 6: Additional Reports & Compliance Audit Archive (`06_ADDITIONAL_REPORTS`)
*Intended for School Management, Auditors, and Executive Quality Assurance.*

| File Name | Format | Description & Role | Status |
| :--- | :--- | :--- | :---: |
| **`README.md`** | Markdown | Executive overview, directory documentation, and milestone resolution matrix. | `DELIVERED` |
| **`AHWS_Website_Gap_Analysis.md`** | Markdown | **Version 5.0 Audited Gap Analysis.** Comprehensive compliance report confirming 100% resolution across all code, media, and design items. | `DELIVERED` |
| **`AHWS_Codebase_Verification_Report.md`** | Markdown | **Version 5.0 Codebase Verification Audit.** Technical audit with exact file names, line citations, component references, and live test proofs. | `DELIVERED` |
| **`AHWS_Website_Gap_Analysis_Final.docx`** | DOCX | Audited gap analysis document in Word format for executive review. | `DELIVERED` |
| **`AHWS_Codebase_Verification_Report.docx`** | DOCX | Technical codebase verification audit in Word format. | `DELIVERED` |
| **`v3_AHWS_Website_Gap_Analysis.docx`** | DOCX | Version 3.1 historical gap analysis baseline. | `ARCHIVED` |
| **`old AHWS_Website_Gap_Analysis.docx`** | DOCX | Initial working gap analysis draft preserved for historical audit trail. | `ARCHIVED` |

---

### Category 7: All Website Assets Repository (`07_ALL_WEBSITE_ASSETS`)
*Intended for Developers, Media Managers, and CMS Implementers seeking uncompressed media files.*

| File / Folder Name | Format | Description & Role | Status |
| :--- | :--- | :--- | :---: |
| **`README.md`** | Markdown | Asset directory organization guide and developer usage instructions. | `DELIVERED` |
| **`documents/`** | Folder / PDFs | Uncompressed school PDFs, mandatory disclosures, planners, syllabus, and forms. | `DELIVERED` |
| **`logos/`** | Folder / PNGs | Official school logo (`AHWS logo.png`), Sprout logo, 360 App logo, and brand badges. | `DELIVERED` |
| **`photos_and_gallery/`** | Folder / Images | 510+ authentic school photos cataloged across all core site sections. | `DELIVERED` |
| **`seo_and_root_files/`** | Folder / Config | Production `sitemap.xml`, `robots.txt`, `llms.txt`, `404.html`, `favicon.ico`, and `favicon.png`. | `DELIVERED` |

---

## 4. Master Technical Specifications Summary

- **Frontend Framework:** React 18 with Vite SPA architecture.
- **Routing:** React Router v6 (`BrowserRouter`) with basename `/ahws_WEBSITE-/` and GitHub Pages SPA fallback (`404.html`).
- **Styling Architecture:** Pure CSS3 Variables (`:root`), strict geometric button radii (`6px` / `8px`), zero pill buttons, zero AI gradients.
- **Color Palette:**
  - Primary Navy: `#1B2A4A`
  - Secondary Gold: `#D4AF37`
  - Accent Gold Hover: `#C5A028`
  - Deep Navy Dark: `#0F1A30`
  - Background Neutral: `#F8FAFC`
  - Dark Surface Neutral: `#0F172A`
  - High Contrast Body Text: `#1E293B` (Contrast ratio >= 7:1 on white).
- **Interactive Micro-Interactions:**
  - Tactile active button scale: `transform: scale(0.97)`.
  - Transitions: `< 300ms` with smooth cubic-bezier or ease-out curves.
  - Tabular Numbers: `font-variant-numeric: tabular-nums` for stat counters, dates, and phone numbers.
- **Form Infrastructure:**
  - Form validation with descriptive inline error messages.
  - Submission state locks with spinner and disabled states.
  - Tactile success notification banners with clear next steps.
  - Instant WhatsApp direct routing dispatch (`https://wa.me/918860455000?text=...`).
- **CBSE Ground Truth Compliance:**
  - Affiliation No.: `2730105`
  - School Code: `85200`
  - Mandatory Disclosures: Publicly accessible at `/mandatory-disclosure` with active PDF links.
  - Transfer Certificate: Searchable registry at `/tc-database`.
- **Parent Video Testimonials:**
  - 7 YouTube Shorts embedded via responsive 9:16 vertical player modal with YouTube HQ thumbnails.
- **Production Build Performance:**
  - Build command: `npm run build` (`vite build`).
  - Build status: 0 errors, 0 warnings, gzip bundle < 80 kB.
