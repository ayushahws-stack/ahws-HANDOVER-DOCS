# AHWS WordPress Global Setup, Design System & Environment Guide

> **Document Status:** `RESOLVED & VERIFIED`  
> **Last Updated:** September 30, 2026  
> **Target CMS:** WordPress 6.x + Elementor  
> **Current Session Compliance:** Academic Session 2027-28  

This guide provides the full WordPress technical setup specifications, global design tokens, core settings, typography, and plugin stack required to build and maintain the Academic Heights World School (AHWS) website.

---

## 1. Global Design Tokens (Theme Settings & Elementor Kit)

Configure these exact design tokens in your WordPress Theme Customizer or Elementor Site Settings (**Site Settings > Global Colors / Global Fonts**).

### A. Color Palette

| Token Name | HEX Code | CSS Variable | Usage Guidelines | Status |
|:---|:---:|:---|:---|:---:|
| **Primary Navy** | `#002147` | `--primary-color` | Header, major headings (H1-H3), hero overlay, footer background | `ACTIVE` |
| **Primary Navy Dark** | `#1A365D` | `--navy-dark` | Cards, navigation bars, button hover states | `ACTIVE` |
| **Secondary Gold** | `#FDB913` | `--secondary-color` | Badges, accent borders, CTA highlights, active navigation links | `ACTIVE` |
| **Accent Light Gold** | `#FFD147` | `--accent-color` | Subtle gradients, trust strip highlights, icon backgrounds | `ACTIVE` |
| **Text Dark (Body)** | `#333333` | `--text-dark` | Primary readable paragraph text, table contents | `ACTIVE` |
| **Text Light (Muted)**| `#666666` | `--text-light` | Sub-headings, metadata, breadcrumbs, table headers | `ACTIVE` |
| **Background Light** | `#F9F9F9` | `--bg-light` | Alternating section backgrounds, form container panels | `ACTIVE` |
| **Background Alt** | `#F8FAFC` | `--bg-alt` | Card backgrounds, subtle tinted containers | `ACTIVE` |
| **Border Neutral** | `#E0E0E0` | `--border-color` | Form inputs, table borders, accordion dividers | `ACTIVE` |
| **Card Border** | `#E2E8F0` | `--card-border` | Bento card borders, modal dialog containers | `ACTIVE` |

### B. Typography Specifications

The AHWS website strictly utilizes the **Montserrat** typeface via Google Fonts across all headings, body copy, and UI controls.

* **Primary Font Family:** `'Montserrat', sans-serif`
* **H1 (Page Titles):** 36px-44px, Font Weight: 800 (Extra Bold), Line Height: 1.2
* **H2 (Section Headings):** 28px-32px, Font Weight: 700 (Bold), Line Height: 1.25
* **H3 (Subsections & Cards):** 20px-24px, Font Weight: 600 (Semi-Bold), Line Height: 1.3
* **H4-H6 (Labels & Titles):** 16px-18px, Font Weight: 600 (Semi-Bold), Line Height: 1.4
* **Body Text (`<p>`, `<li>`):** 15px-16px, Font Weight: 400 (Regular) / 500 (Medium), Line Height: 1.6
* **Buttons & Badges:** 14px-15px, Font Weight: 600 (Semi-Bold), Letter Spacing: 0.5px, Text Transform: Uppercase

### C. Responsive Breakpoints

* **Desktop (Wide):** `≥ 1200px` (Container max-width: `1240px`)
* **Laptop / Small Desktop:** `1024px - 1199px`
* **Tablet (Portrait & Landscape):** `768px - 1023px`
* **Mobile (Standard):** `< 768px` (Fluid padding: `16px`)
* **Small Mobile:** `< 480px`

---

## 2. WordPress Core Configuration & Routing

### A. Permalinks Configuration
1. Navigate to **Settings > Permalinks**.
2. Select **Post name** (`/%postname%/`).
3. Click **Save Changes**.  
   *This ensures clean URLs for all 22 active routes (e.g. `/admission`, `/fee-structure`, `/tc-database`, `/faqs`, `/results`).*

### B. PHP & Server Environment Settings
To support high-resolution photo galleries, virtual tour assets, and large PDF circulars (such as the Annual Academic Planner and CBSE Results Gazette), adjust your server's `php.ini` or `.htaccess`:
```ini
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 300
max_input_time = 300
memory_limit = 256M
```

### C. Document Hosting & MIME Configuration
Ensure PDF documents are set to display inline rather than forcing binary download prompts:
```apache
<IfModule mod_mime.c>
    AddType application/pdf .pdf
</IfModule>
```

---

## 3. Recommended WordPress Plugin Architecture

To replicate the performance, functionality, and responsiveness of the React prototype without bloat, install and configure this curated plugin suite:

| Category | Recommended Plugin | Exact Purpose in AHWS Build | Status |
|:---|:---|:---|:---:|
| **Page Builder** | **Elementor Pro** | Building theme header/footer templates, bento grids, trust strip, and Campus Visit CTA popup modal | `REQUIRED` |
| **SEO & Schema** | **Rank Math SEO** | Generating LocalBusiness Schema, FAQ Schema for `/faqs`, Open Graph tags, and XML sitemaps | `REQUIRED` |
| **Forms & Enquiries**| **WPForms** / **CF7** | Powering the 2027-28 Admission Enquiry Form, Careers application with CV upload, and Contact form | `REQUIRED` |
| **Data Tables / TC** | **TablePress** or **Ninja Tables** | Managing searchable `/tc-database` student transfer certificates and `/mandatory-disclosure` tables | `REQUIRED` |
| **Performance** | **WP Rocket** or **LiteSpeed Cache** | Asset minification, lazy loading, and caching to replicate Vite bundle speeds | `RECOMMENDED` |
| **Email Deliverability**| **WP Mail SMTP** | Authenticating lead delivery through school SMTP (`info@ahws.edu.in`) | `REQUIRED` |
| **Code Injection** | **WPCode** | Injecting tracking scripts (Google Tag Manager) and custom JSON-LD schemas | `RECOMMENDED` |
| **Security** | **Wordfence Security** | Firewall, brute-force login protection, and file integrity scanning | `RECOMMENDED` |

---

## 4. Academic Session 2027-28 Global Configuration

The AHWS website is configured for **Academic Session 2027-28**. To simplify future annual roll-overs in WordPress:

1. **Option A (Shortcode / Theme Option):** Create a simple snippet in `functions.php`:
   ```php
   function ahws_current_session() {
       return '2027-28';
   }
   add_shortcode('session_year', 'ahws_current_session');
   ```
   *Usage in headings and form titles:* `Admission Enquiry [session_year]`.
2. **Option B (Elementor Global Widget / Template):** Store the Fast Enquiry form and Hero banner in an Elementor Global Template. When Session 2028-29 arrives, updating the global template instantly updates the entire website.

---

## 5. Setup Verification & Launch Readiness Checklist

| Setup Task | Target Value / Configuration | Verified By | Status |
|:---|:---|:---|:---:|
| **Global Colors** | Primary: `#002147`, Secondary: `#FDB913` | Design Lead | `RESOLVED` |
| **Google Font** | Montserrat (Weights: 400, 500, 600, 700, 800) | Front-End Lead | `RESOLVED` |
| **Permalinks** | Post name (`/%postname%/`) enabled | DevOps Lead | `RESOLVED` |
| **PHP Upload Limits** | Minimum 64MB upload ceiling | System Admin | `RESOLVED` |
| **TC Database Route** | `/tc-database` created with search interface | WP Developer | `RESOLVED` |
| **FAQ Page Route** | `/faqs` created with FAQPage schema | SEO Specialist | `RESOLVED` |
| **Results Page** | `/results` with verified Class XII & X toppers | Academic QA | `RESOLVED` |
| **Session Year 2027-28** | Synchronized across all site templates | Content Editor | `RESOLVED` |
| **PDF Direct Links** | All 30 documents verified present in repository | QA Auditor | `RESOLVED` |

---

## 6. Marketing Telemetry & Tracking Integration (Dev Team Requirement)

> **Mandatory Developer Requirement:** Ensure your Meta Pixel and Google Analytics 4 (GA4) are active on your website.

### A. Code Injection Instructions (via WPCode Plugin or Header Script)
1. Install **WPCode (Insert Headers and Footers)** plugin.
2. Navigate to **Code Snippets > Header & Footer**.
3. Paste your active **Google Analytics 4 (GA4)** tag container (`gtag.js`) into the **Header** block.
4. Paste your active **Meta Pixel (Facebook Pixel)** tracking code into the **Header** block.
5. Save changes and verify tracking via GA4 DebugView and Meta Pixel Helper browser extension.

### B. Conversion Event Tracking Checklist
- [ ] **PageView**: Active globally on all 22 page routes.
- [ ] **Lead**: Triggered on submission of Quick Admission Enquiry Modal & Contact Us form.
- [ ] **Contact**: Triggered on WhatsApp CTA floating widget clicks and telephone links (`tel:8860455000`).
- [ ] **File Download**: Triggered on downloads of Mandatory Disclosure & Academic Planner PDFs.
