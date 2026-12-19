# ACADEMIC HEIGHTS WORLD SCHOOL (AHWS)
## Complete WordPress Website Recreation Blueprint
**Document Target:** Full-Stack WordPress Developers & CMS Implementers  
**Goal:** Rebuild the exact AHWS React production site inside WordPress with 100% visual, structural, and functional parity.  
**Document Version:** 5.0 (Final Delivery)  
**Target Academic Session:** 2027-28  
**Last Updated:** November 4, 2026  
**CBSE Affiliation No:** 2730105 | **School Code:** 85200  

---

## 1. Executive Rebuilding Strategy

This document serves as the **master blueprint** for a WordPress developer to build a 1:1 WordPress equivalent of the AHWS React web application (`https://ayushahws-stack.github.io/ahws_WEBSITE-/`).

By following this guide, the resulting WordPress site will match the React site in:
1. **Visual Design & Typography:** Montserrat font family, Navy `#1B2A4A` & Gold `#D4AF37` palette, geometric 6px/8px button radii, responsive breakpoints.
2. **Page Content & Structure:** All 24 routes, headings, tables, legal policies, and exact text copy.
3. **Interactive Components:** Side-by-side Hero, Navy Trust Strip, 7 YouTube Shorts parent testimonials, Campus Visit WhatsApp Modal, TC Database search, Accordion FAQ page.
4. **Media & Documents:** 510+ authentic photos, verified board toppers, and downloadable disclosure PDFs.
5. **Anti-Vibe Design Discipline:** Zero pill-shaped buttons, zero purple gradients, zero fake reviews/metrics, zero emojis, zero em-dashes, zero "made with ai" badges.

---

## 2. WordPress Architecture & Plugin Stack

### Recommended Stack
- **WordPress Version:** 6.x
- **Base Theme:** `Hello Elementor` (Lightweight blank starter theme)
- **Page Builder:** `Elementor Pro` (or Elementor Free + Custom Code)
- **SEO & Structured Data:** `Rank Math SEO Pro` (for FAQ Schema, EducationalOrganization Schema, XML Sitemaps)
- **Data Tables (TC Search & Disclosures):** `TablePress` (with DataTables JS extension) or `Ninja Tables Pro`
- **Forms & WhatsApp Redirection:** `WPForms Pro` or `Elementor Pro Forms`
- **Performance & WebP:** `WP Rocket` + `WebP Express` (or LiteSpeed Cache)
- **SMTP Delivery:** `WP Mail SMTP` (configured with `info@ahws.edu.in` via Google Workspace / SendGrid)

---

## 3. Global Design System & Stylesheet Import

### 1. Typography & Google Fonts
In Elementor **Site Settings > Typography** (or Theme Customizer):
- **Primary Font Family:** `'Montserrat', sans-serif`
- **Headings (H1 - H6):** Montserrat (Font Weight: `700` or `800`, Navy `#1B2A4A`)
- **Body Text:** Montserrat (Font Weight: `400` or `500`, Color `#0F172A`, Line Height: `1.7`)

### 2. Color Tokens & Variables
Configure the exact AHWS color palette in Elementor **Site Settings > Global Colors**:
```css
:root {
  --primary: #1B2A4A; /* Deep Navy (Headers, Buttons, Footers) */
  --secondary: #D4AF37; /* Warm Academic Gold (CTAs, Highlights, Badges) */
  --accent: #C5A028; /* Accent Gold Hover */
  --surface: #ffffff; /* Card Backgrounds */
  --light-bg: #f8fafc; /* Section Backgrounds */
  --text-dark: #0f172a; /* Primary Reading Text */
  --text-light: #64748b; /* Muted Captions & Subtitles */
  --border-radius-sm: 6px; /* Button Radius (Strictly No Pill) */
  --border-radius-md: 8px; /* Card Radius */
}
```

### 3. CSS Stylesheet Import
Copy the pre-built handover CSS files from `02_WORDPRESS_DEVELOPER_PACKAGE/CSS_STYLESHEETS/`:
1. Open `ahws-elementor.css` and `ahws-standard.css`.
2. Go to **Appearance > Customize > Additional CSS** (or Elementor **Site Settings > Custom CSS**).
3. Paste the entire stylesheet content and click **Publish**.

---

## 4. Page-by-Page WordPress Rebuilding Blueprint (All 24 Routes)

### Page 1: Home Page (`/`)
* **WordPress Page Title:** `Home` (Set Template: `Elementor Canvas` or `Header & Footer`)
* **Permalinks:** `https://your-domain.com/`
* **Copy Source:** `02_WORDPRESS_DEVELOPER_PACKAGE/AHWS_Page_Copy.md` (Section: Home)

#### Key Sections to Recreate:
1. **Hero Section (Side-by-Side Video & Form):**
   - Create a 2-column section (`.hero-container`).
   - **Left Column:** Elementor Video Widget (`.hero-video-wrap`) with silent autoplay overview video and sound toggle.
   - **Right Column:** Form Widget (`.hero-form-container`) titled `ADMISSION ENQUIRY 2027-28`. Fields: *Parent Name, 10-Digit Mobile, Grade (Pre-Nursery to Class XII)*.
2. **Navy Trust Strip Component (`.trust-strip`):**
   - Insert an HTML widget directly below Hero with exact verified metrics:
     ```html
     <section class="trust-strip">
       <div class="container">
         <div class="trust-strip-grid">
           <div class="trust-item"><span class="trust-number">CBSE</span><span class="trust-label">Affiliated #2730105</span></div>
           <div class="trust-item"><span class="trust-number">150+</span><span class="trust-label">CCTV Cameras</span></div>
           <div class="trust-item"><span class="trust-number">6,000+</span><span class="trust-label">Library Books</span></div>
           <div class="trust-item"><span class="trust-number">9</span><span class="trust-label">Sports Offered</span></div>
           <div class="trust-item"><span class="trust-number">100%</span><span class="trust-label">CBSE Pass Rate</span></div>
           <div class="trust-item"><span class="trust-number">50+</span><span class="trust-label">Awards Won</span></div>
         </div>
       </div>
     </section>
     ```
3. **Campus Visit CTA & WhatsApp Modal:**
   - Create an Elementor Popup with fields: *Parent Name, Phone, Child Grade, Preferred Visit Date*.
   - Trigger button: **Book a Campus Visit**.
   - On Form Submit, execute JS redirect:
     ```javascript
     const msg = `Hello AHWS, I would like to book a campus visit.\nName: ${name}\nPhone: ${phone}\nGrade: ${grade}\nDate: ${date}`;
     window.open(`https://wa.me/918860455000?text=${encodeURIComponent(msg)}`, '_blank');
     ```
4. **All 7 YouTube Shorts Parent Testimonials:**
   - Create a 3+3+1 centered grid / swiper carousel with vertical 9:16 card aspect ratio.
   - Embed poster thumbnails: `https://img.youtube.com/vi/{id}/hqdefault.jpg`.
   - On click, open a 9:16 lightbox modal player with embed iframe: `https://www.youtube.com/embed/{id}?autoplay=1&rel=0`.
   - Video IDs: `l4U246_1EXg`, `bE4JHoZbJl0`, `Cl6OWcZ0phc`, `vCmW2C53S8s`, `mqET9cpzXFo`, `RZt2xw9BJW0`, `38Sh-4oAPl8`.
5. **6 Bento Facility Cards & 6 Pillars of "Why AHWS"**
6. **A Day at AHWS Visual Timeline (8 Steps)**

---

### Page 2: Verified Board Results (`/results`)
* **WordPress Page Slug:** `/results`
* **Copy Source:** `AHWS_Page_Copy.md` (Section: Results)
* **Verified Topper Data to Insert:**
  - **Rank 1:** Utsav Jain - **96%** Economics, **93%** Accountancy (Commerce)
  - **Rank 2:** Darsh Sanoria - **95%** Business Studies, **92%** Accountancy (Commerce)
  - **Rank 3:** Harshad Mahor - **92%** Business Studies, **91%** Physical Education (Commerce)
- **PDF Download Button:** Link button to `/wp-content/uploads/mandatory-disclosure/last-three-years-cbse-result.pdf`.

---

### Page 3: Transfer Certificate (TC) Database (`/tc-database`)
* **WordPress Page Slug:** `/tc-database`
* **Copy Source:** `AHWS_Page_Copy.md` (Section: TC Database)
* **Implementation:** TablePress or Ninja Tables table with live search by Student Name or Admission Number.

---

### Page 4: Standalone Parent FAQs (`/faqs`)
* **WordPress Page Slug:** `/faqs`
* **Copy Source:** `AHWS_Page_Copy.md` (Section: FAQs)
* **Implementation:** Elementor Accordion with 22 categorized questions and Rank Math FAQ Schema markup.

---

### Page 5: Mandatory CBSE Disclosures (`/mandatory-disclosure`)
* **WordPress Page Slug:** `/mandatory-disclosure`
* **Copy Source:** `AHWS_Page_Copy.md` (Section: Mandatory Disclosure)
* **Implementation:** 5 responsive data tables with horizontal scroll wrapper and 30 PDF download links.

---

### Page 6: Privacy Policy (`/privacy-policy`)
* **WordPress Page Slug:** `/privacy-policy`
* **Copy Source:** `AHWS_Page_Copy.md` (Section: Privacy Policy)
* **Implementation:** Clean long-form educational data privacy terms, student record disclosures, and grievance contact.

---

### Page 7: Terms and Conditions (`/terms-and-conditions`)
* **WordPress Page Slug:** `/terms-and-conditions`
* **Copy Source:** `AHWS_Page_Copy.md` (Section: Terms and Conditions)
* **Implementation:** Comprehensive institutional admission conditions, fee policies, student conduct rules, and jurisdiction.

---

### Page 8-24: Remaining Site Pages
Follow `AHWS_Page_Copy.md` for raw text and `AHWS_Site_Architecture_Guide.md` for permalinks:
- **About Us (`/about`)** - Leadership profiles (Director Rosy Ahuja, Principal Rachna Anand, Harish Nagpal).
- **Curriculum (`/curriculum` & `/academics`)** - SPROUT framework, academic stages, 6-step learning journey, planner PDFs.
- **Beyond Curriculum (`/beyond-curriculum`)** - 9 Sports portfolio, Taekwondo, Language Lab, Decode Startup.
- **We Teach Life (`/we-teach-life`)** - Community service, paper bag drives, eldercare visits.
- **Well-being & Counselling (`/well-being`)** - Dr. Rashmi Bajaj Singh (28+ yrs exp), counselling galleries.
- **Admissions (`/admission`)** - Session 2027-28 guidelines, age criteria, admission workflow.
- **Fee Structure (`/fee-structure`)** - Transparent fee schedules for all classes.
- **Notice Board (`/notice-board`)** - Circulars, calendar downloads, official announcements.
- **School Events (`/events`)** - Event photo galleries, annual days, sports meets.
- **Photo & Video Gallery (`/gallery` & `/campus`)** - Filterable photo grid across 10 campus categories.
- **Alumni Network (`/alumni`)** - Alumni testimonials and registration form.
- **Careers at AHWS (`/careers`)** - Academic openings, application form, CV submission.
- **Safety Committees (`/committees`)** - POCSO, POSH, Anti-Bullying, Disaster Management tables.
- **Educational Blog (`/blog`)** - Long-form parent guides with reading time and search.
- **Contact Us (`/contact`)** - Map embed, phone numbers, email, social links.

---

## 5. Master Verification & Sign-off Matrix

| WordPress Page / Module | Verification Checklist | Status Target |
| :--- | :--- | :---: |
| **Global Fonts** | Montserrat loaded across body and headings | `REQUIRED` |
| **Color Scheme** | Navy `#1B2A4A`, Gold `#D4AF37`, Slate `#0F172A` | `REQUIRED` |
| **Button Geometry** | Strict 6px/8px radii (0 pill buttons) | `REQUIRED` |
| **Session Year** | All badges, forms, and headers reflect `Session 2027-28` | `REQUIRED` |
| **Hero Side-by-Side** | Video + Form render side-by-side on desktop, stack on mobile | `REQUIRED` |
| **Trust Strip** | 6 verified metrics render cleanly below hero | `REQUIRED` |
| **7 Shorts Testimonials** | 3+3+1 centered grid with 9:16 vertical player modal | `REQUIRED` |
| **Toppers Data** | Utsav Jain (96%), Darsh Sanoria (95%), Harshad Mahor (92%) | `REQUIRED` |
| **TC Search Engine** | `/tc-database` searchable by Admission No. / Name | `REQUIRED` |
| **Parent FAQ Page** | `/faqs` accordion live with Rank Math FAQ Schema | `REQUIRED` |
| **Legal Compliance** | `/privacy-policy` and `/terms-and-conditions` live | `REQUIRED` |
| **PDF Downloads** | All 30 document buttons return HTTP 200 OK | `REQUIRED` |
| **Mobile Responsiveness** | Tables scroll horizontally; zero layout breakages | `REQUIRED` |
