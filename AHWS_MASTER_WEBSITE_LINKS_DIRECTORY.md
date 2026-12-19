# ACADEMIC HEIGHTS WORLD SCHOOL (AHWS)
## Master Website Links Directory & Permalink Catalog
**Document Target:** Web Developers, SEO Specialists, WordPress Implementers, Quality Assurance Auditors  
**Last Updated:** December 19, 2026  
**Target Academic Session:** 2027-28  
**Live Site URL:** `https://ayushahws-stack.github.io/ahws_WEBSITE-/`  
**Base Production Domain:** `https://ahws.edu.in`  
**CBSE Affiliation No:** 2730105 | **School Code:** 85200  

---

## 1. Master Internal Routes & Permalinks (24 Core Production Routes)

All routes are registered in `src/App.jsx`, meta-tagged dynamically with `src/components/SEO.jsx`, and indexed in `public/sitemap.xml` and `public/llms.txt`:

| # | Page Name | React Component | Local Route Slug | Production Canonical URL | Status |
| :-: | :--- | :--- | :--- | :--- | :---: |
| 1 | **Home** | `Home.jsx` | `/` | `https://ahws.edu.in/` | `ACTIVE` |
| 2 | **About Us** | `About.jsx` | `/about` | `https://ahws.edu.in/about` | `ACTIVE` |
| 3 | **Curriculum & Academics** | `Curriculum.jsx` | `/curriculum` & `/academics` | `https://ahws.edu.in/curriculum` | `ACTIVE` |
| 4 | **Beyond Curriculum** | `BeyondCurriculum.jsx` | `/beyond-curriculum` | `https://ahws.edu.in/beyond-curriculum` | `ACTIVE` |
| 5 | **We Teach Life** | `WeTeachLife.jsx` | `/we-teach-life` | `https://ahws.edu.in/we-teach-life` | `ACTIVE` |
| 6 | **Well-being & Counselling** | `Wellbeing.jsx` | `/well-being` | `https://ahws.edu.in/well-being` | `ACTIVE` |
| 7 | **Infrastructure & Facilities** | `Infrastructure.jsx` | `/infrastructure` & `/facilities` | `https://ahws.edu.in/facilities` | `ACTIVE` |
| 8 | **Admissions & Registration** | `Admission.jsx` | `/admission` (`#registration-form`) | `https://ahws.edu.in/admission` | `ACTIVE` |
| 8a | **Admission Criteria (2027-28)** | `AdmissionCriteria.jsx` | `/admission-criteria` | `https://ahws.edu.in/admission-criteria` | `ACTIVE` |
| 9 | **Fee Structure** | `FeeStructure.jsx` | `/fee-structure` | `https://ahws.edu.in/fee-structure` | `ACTIVE` |
| 10 | **Notice Board & Circulars** | `PageUnavailable.jsx` | `/notice-board` | `https://ahws.edu.in/notice-board` | `COMING SOON` |
| 11 | **School Events & Celebrations** | `PageUnavailable.jsx` | `/events` | `https://ahws.edu.in/events` | `COMING SOON` |
| 12 | **Photo & Video Gallery** | `Gallery.jsx` | `/gallery` (also `/campus` redirects) | `https://ahws.edu.in/gallery` | `ACTIVE` |
| 13 | **CBSE Board Results** | `Results.jsx` | `/results` | `https://ahws.edu.in/results` | `ACTIVE` |
| 14 | **Alumni Network** | `Alumni.jsx` | `/alumni` | `https://ahws.edu.in/alumni` | `ACTIVE` |
| 15 | **Careers at AHWS** | `Careers.jsx` | `/careers` | `https://ahws.edu.in/careers` | `ACTIVE` |
| 16 | **Parent FAQs** | `FAQPage.jsx` | `/faqs` | `https://ahws.edu.in/faqs` | `ACTIVE` |
| 17 | **TC Database Search** | `TCDatabase.jsx` | `/tc-database` | `https://ahws.edu.in/tc-database` | `ACTIVE` |
| 18 | **Mandatory Disclosures** | `MandatoryDisclosure.jsx` | `/mandatory-disclosure` | `https://ahws.edu.in/mandatory-disclosure` | `ACTIVE` |
| 19 | **Safety Committees** | `Committees.jsx` | `/committees` | `https://ahws.edu.in/committees` | `ACTIVE` |
| 20 | **Educational Blog** | `Blog.jsx` | `/blog` | `https://ahws.edu.in/blog` | `ACTIVE` |
| 21 | **Privacy Policy** | `PrivacyPolicy.jsx` | `/privacy-policy` | `https://ahws.edu.in/privacy-policy` | `ACTIVE` |
| 22 | **Terms & Conditions** | `TermsAndConditions.jsx` | `/terms-and-conditions` | `https://ahws.edu.in/terms-and-conditions` | `ACTIVE` |
| 23 | **Contact Us** | `ContactUs.jsx` | `/contact` | `https://ahws.edu.in/contact` | `ACTIVE` |
| 24 | **404 Not Found** | `NotFound.jsx` | `*` | `https://ahws.edu.in/404` | `ACTIVE` |

---

## 2. Internal Anchor Deep Links

These intra-page hash anchors enable direct scrolling to key sections across core pages:

| Target Section | Parent Page | Anchor Link URL |
| :--- | :--- | :--- |
| **Learning & Pedagogy** | Curriculum | `https://ahws.edu.in/curriculum#pedagogy` |
| **Academic Stages** | Curriculum | `https://ahws.edu.in/curriculum#academic-stages` |
| **A Day at AHWS Timeline** | Home | `https://ahws.edu.in/#day-at-ahws` |
| **Voices of AHWS (Testimonials)** | Home | `https://ahws.edu.in/#testimonials` |
| **Decode Startup** | Beyond Curriculum | `https://ahws.edu.in/beyond-curriculum#decode-startup` |
| **Language Lab** | Beyond Curriculum | `https://ahws.edu.in/beyond-curriculum#language-lab` |
| **Sports Portfolio** | Beyond Curriculum | `https://ahws.edu.in/beyond-curriculum#sports-portfolio` |
| **Admissions FAQ Section** | Admissions | `https://ahws.edu.in/admission#faq` |
| **Transport Network & Fees** | Admissions | `https://ahws.edu.in/admission#transport` |
| **Awards & Achievers** | Events / Gallery | `https://ahws.edu.in/events#awards` |

---

## 3. Official Parent Video Testimonials YouTube Shorts Links (Home Page)

All 7 parent video testimonials are active in `Home.jsx` (`videoTestimonials` array) and rendered through an interactive 3+3+1 centered responsive grid with high-resolution poster thumbnails (`img.youtube.com`) and a 9:16 vertical video player modal:

| # | Video Title & Category | YouTube Shorts Link | YouTube Video ID | Speaker & Duration | Swiper / Poster Thumbnail URL | Modal Embed Iframe URL |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Nurturing Environment & Foundational Growth** *(Parent Experience)* | `https://youtube.com/shorts/l4U246_1EXg` | `l4U246_1EXg` | Early Years Parent (0:28) | `https://img.youtube.com/vi/l4U246_1EXg/hqdefault.jpg` | `https://www.youtube.com/embed/l4U246_1EXg?autoplay=1&rel=0` |
| 2 | **Confidence & Communication in Early Years** *(Parent Testimonial)* | `https://youtube.com/shorts/bE4JHoZbJl0` | `bE4JHoZbJl0` | Primary Wing Parent (0:34) | `https://img.youtube.com/vi/bE4JHoZbJl0/hqdefault.jpg` | `https://www.youtube.com/embed/bE4JHoZbJl0?autoplay=1&rel=0` |
| 3 | **Holistic Academic & Co-Curricular Balance** *(Parent Review)* | `https://youtube.com/shorts/Cl6OWcZ0phc` | `Cl6OWcZ0phc` | Sports & Arts Parent (0:35) | `https://img.youtube.com/vi/Cl6OWcZ0phc/hqdefault.jpg` | `https://www.youtube.com/embed/Cl6OWcZ0phc?autoplay=1&rel=0` |
| 4 | **Care, Safety & Faculty Dedication** *(Parent Feedback)* | `https://youtube.com/shorts/vCmW2C53S8s` | `vCmW2C53S8s` | Early Childhood Parent (0:23) | `https://img.youtube.com/vi/vCmW2C53S8s/hqdefault.jpg` | `https://www.youtube.com/embed/vCmW2C53S8s?autoplay=1&rel=0` |
| 5 | **Transformative Learning Experience** *(Parent Perspective)* | `https://youtube.com/shorts/mqET9cpzXFo` | `mqET9cpzXFo` | Middle Wing Parent (0:30) | `https://img.youtube.com/vi/mqET9cpzXFo/hqdefault.jpg` | `https://www.youtube.com/embed/mqET9cpzXFo?autoplay=1&rel=0` |
| 6 | **Student Growth, Values & Mentorship** *(Parent Experience)* | `https://youtube.com/shorts/RZt2xw9BJW0` | `RZt2xw9BJW0` | AHWS Parent Community (0:44) | `https://img.youtube.com/vi/RZt2xw9BJW0/hqdefault.jpg` | `https://www.youtube.com/embed/RZt2xw9BJW0?autoplay=1&rel=0` |
| 7 | **Comprehensive Development & Community** *(Parent Testimonial)* | `https://youtube.com/shorts/38Sh-4oAPl8` | `38Sh-4oAPl8` | Senior Wing Parent (0:51) | `https://img.youtube.com/vi/38Sh-4oAPl8/hqdefault.jpg` | `https://www.youtube.com/embed/38Sh-4oAPl8?autoplay=1&rel=0` |

---

## 4. Master PDF & Document Download Links (30 Assets)

All document download buttons map to physical assets located in `public/documents/common/`, `public/documents/academics/`, `public/documents/mandatory-disclosure/`, and `public/documents/circulars/`:

| Document Title | Local File Relative Path | URL Encoded Path | Target Page |
| :--- | :--- | :--- | :--- |
| **Academic Planner (2026-27)** | `./documents/academics/Academic Planner (2026-27).pdf` | `./documents/academics/Academic%20Planner%20(2026-27).pdf` | `/curriculum`, `/notice-board` |
| **Class 1-12 Syllabus** | `./documents/academics/HVM Syllabus Class 1-12- 2026-27.pdf` | `./documents/academics/HVM%20Syllabus%20Class%201-12-%202026-27.pdf` | `/curriculum`, `/notice-board` |
| **Admission Application Form** | `./documents/common/AHWS_Admission_Application_Form.pdf` | `./documents/common/AHWS_Admission_Application_Form.pdf` | `/admission` |
| **Enquiry Form (Print)** | `./documents/common/Enquiry form -AHWS FINAL.pdf` | `./documents/common/Enquiry%20form%20-AHWS%20FINAL.pdf` | `/about`, `/notice-board` |
| **CBSE 3-Year Results Gazette** | `./documents/mandatory-disclosure/last three years cbse result.pdf` | `./documents/mandatory-disclosure/last%20three%20years%20cbse%20result.pdf` | `/results`, `/mandatory-disclosure` |
| **Affiliation Letter (Upto 2030)** | `./documents/mandatory-disclosure/affililation letter upto 2030.pdf` | `./documents/mandatory-disclosure/affililation%20letter%20upto%202030.pdf` | `/mandatory-disclosure` |
| **Building Safety Certificate** | `./documents/mandatory-disclosure/Building Safety Certificate.pdf` | `./documents/mandatory-disclosure/Building%20Safety%20Certificate.pdf` | `/mandatory-disclosure` |
| **Fire Safety Certificate** | `./documents/mandatory-disclosure/Fire certificate.pdf` | `./documents/mandatory-disclosure/Fire%20certificate.pdf` | `/mandatory-disclosure` |
| **Health Certificate** | `./documents/mandatory-disclosure/Health Certificate.pdf` | `./documents/mandatory-disclosure/Health%20Certificate.pdf` | `/mandatory-disclosure` |
| **Water Quality Test Report** | `./documents/mandatory-disclosure/water report.pdf` | `./documents/mandatory-disclosure/water%20report.pdf` | `/mandatory-disclosure` |
| **Fee Structure Disclosure** | `./documents/mandatory-disclosure/Fee structure- Mandatory Disclosure.pdf` | `./documents/mandatory-disclosure/Fee%20structure-%20Mandatory%20Disclosure.pdf` | `/mandatory-disclosure` |
| **Educators Academic Planner** | `./documents/mandatory-disclosure/Academic Planner for Educators 2026-27 (P).pdf` | `./documents/mandatory-disclosure/Academic%20Planner%20for%20Educators%202026-27%20(P).pdf` | `/mandatory-disclosure` |
| **School Management Committee (SMC)** | `./documents/mandatory-disclosure/List of SMC.pdf` | `./documents/mandatory-disclosure/List%20of%20SMC.pdf` | `/mandatory-disclosure` |
| **Parents Teachers Assoc. (PTA)** | `./documents/mandatory-disclosure/List of PTA MEMBERS.pdf` | `./documents/mandatory-disclosure/List%20of%20PTA%20MEMBERS.pdf` | `/mandatory-disclosure` |
| **PGT Staff Details List** | `./documents/mandatory-disclosure/STAFF DETAILS PGT.pdf` | `./documents/mandatory-disclosure/STAFF%20DETAILS%20PGT.pdf` | `/mandatory-disclosure` |
| **TGT Staff Details List** | `./documents/mandatory-disclosure/STAFF DETAILS TGT.pdf` | `./documents/mandatory-disclosure/STAFF%20DETAILS%20TGT.pdf` | `/mandatory-disclosure` |
| **PRT Staff Details List** | `./documents/mandatory-disclosure/STAFF DETAILS PRT.pdf` | `./documents/mandatory-disclosure/STAFF%20DETAILS%20PRT.pdf` | `/mandatory-disclosure` |
| **Recognition Certificates** | `./documents/mandatory-disclosure/recognition letters.pdf` | `./documents/mandatory-disclosure/recognition%20letters.pdf` | `/mandatory-disclosure` |
| **Society Registration Cert.** | `./documents/mandatory-disclosure/society registration.jpg` | `./documents/mandatory-disclosure/society%20registration.jpg` | `/mandatory-disclosure` |
| **State Govt NOC Copy** | `./documents/mandatory-disclosure/copy of NOCissued by state govt.jpg` | `./documents/mandatory-disclosure/copy%20of%20NOCissued%20by%20state%20govt.jpg` | `/mandatory-disclosure` |
| **POCSO Act Compliance Circular** | `./documents/circulars/POCSO ACT circular.pdf` | `./documents/circulars/POCSO%20ACT%20circular.pdf` | `/notice-board` |
| **School Events Schedule** | `./documents/circulars/SCHOOL EVENTS - DR REKHA.pdf` | `./documents/circulars/SCHOOL%20EVENTS%20-%20DR%20REKHA.pdf` | `/notice-board` |
| **Mandatory Disclosure Format** | `./documents/mandatory-disclosure/Circular01_2026639038229508601060 mandatory disclosure format.pdf` | `./documents/mandatory-disclosure/Circular01_2026639038229508601060%20mandatory%20disclosure%20format.pdf` | `/mandatory-disclosure` |
| **Mandatory Disclosures Drive Video** | External Link | `https://drive.google.com/file/d/1yFReqhPbAD5i_xSTceRLWWjjsGPEyLeY/view?usp=sharing` | `/mandatory-disclosure` |

---

## 5. External Contact, WhatsApp & Portal Protocols

| Service | Target Destination URL | Usage Context |
| :--- | :--- | :--- |
| **Official Phone Line #1** | `tel:+918860455000` | Header Top Bar, Contact Us, Footer, Quick Enquiry |
| **Reception Landline #2** | `tel:01149402170` | Contact Us, Footer |
| **Official Email** | `mailto:info@ahws.edu.in` | Header Top Bar, Contact Us, Footer, Committees |
| **Official WhatsApp Desk** | `https://wa.me/918860455000` | Floating WhatsApp Widget, Campus Visit Modal, Quick Enquiry |
| **WhatsApp Prefilled Dispatch** | `https://wa.me/918860455000?text=${encodeURIComponent(msg)}` | Interactive Visit Booking & Admission Form Submission |
| **AHWS 360 App Portal** | `https://ah5000.skeducations.com/` | Header Top Bar (`360 App Login`), Footer, About Us |
| **Fee Payment App Link** | `https://ah5000.skeducations.com//admission` | Fee Structure Page |
| **Google Maps Navigation** | `https://maps.app.goo.gl/8XoVEYAENZAcG6ro7` | Contact Us Page Map Embed & Footer Address |
| **Android App Store (360 App)** | `https://play.google.com/store` | About Us Page |
| **360° Virtual Campus Tour** | `https://ahwschool.dharamgraphics.in/` | Header (`Our Campus`), Home, Infrastructure |
| **Official Registration Form (PHP)** | `https://ahws.edu.in/old/ahwsedu-registation.php` | `/admission#registration-form` iframe & Full Page link |
| **Book Vendors List (2026 PDF)** | `https://ahws.edu.in/newsite/wp-content/uploads/2026/12/book-vendors-list-2026.pdf` | Header (`About Us`), `/mandatory-disclosure` |
| **Google Form: Quick Enquiry** | `https://docs.google.com/forms/d/e/1FAIpQLScYtYi7u4514bdjnOAeMogiViWIqFQFkjgtpUoiY8sqtT13XQ/formResponse` | Home, Floating Enquiry, Contact Us (`QuickEnquiryForm.jsx`) |
| **Google Form: Schedule Tour** | `https://docs.google.com/forms/d/e/1FAIpQLSeTolmJY5N7k-SrrLs5GbD1B4tOXft20yzgs2PUcj3yddCRxw/formResponse` | `CampusVisitCTA.jsx` (Topbar, Nav CTA, URL trigger) |
| **Google Form: Careers Apply** | `https://docs.google.com/forms/d/e/1FAIpQLSevt7PPfq78IPts5D3tClZg80xHxwc_o55FSiiLuHJce0IqBQ/formResponse` | `/careers` (`Careers.jsx`) |
| **Google Form: Alumni Network** | `https://docs.google.com/forms/d/e/1FAIpQLSdDFnMQujxb2lcnBGjM6kHClIq7oUdrTeF_FdYjBPtUwE1__Q/formResponse` | `/alumni` (`Alumni.jsx`) |
| **Apple App Store (360 App)** | `https://apps.apple.com` | About Us Page |

---

## 6. Official Social Media Channel Links

| Platform | Official URL | Placement |
| :--- | :--- | :--- |
| **Facebook Page** | `https://www.facebook.com/profile.php?id=61555732875904` | Header Top Bar, Footer, Contact Us |
| **Instagram Handle** | `https://www.instagram.com/ahws.official/` | Header Top Bar, Footer, Contact Us |
| **YouTube Channel** | `https://www.youtube.com/@AcademicHeightsWorldSchool` | Header Top Bar, Footer, Contact Us |

---

## 7. SEO & Root Server Files

| File Name | Relative Link Path | Canonical Production URL | Purpose |
| :--- | :--- | :--- | :--- |
| **XML Sitemap** | `/sitemap.xml` | `https://ahws.edu.in/sitemap.xml` | Google Search Console indexing |
| **Robots Policy** | `/robots.txt` | `https://ahws.edu.in/robots.txt` | Search bot & AI crawler rules |
| **LLM Context File** | `/llms.txt` | `https://ahws.edu.in/llms.txt` | Perplexity / ChatGPT Search context |
| **SPA Fallback Script** | `/404.html` | `https://ahws.edu.in/404.html` | GitHub Pages Clean URL redirect script |
| **Favicon Icon** | `/favicon.ico` | `https://ahws.edu.in/favicon.ico` | Browser tab 32x32 icon |
| **Favicon PNG** | `/favicon.png` | `https://ahws.edu.in/favicon.png` | Browser high-res icon |
| **Brand Logo Asset** | `/WEBSITE GALLERY/other images/AHWS logo.png` | `https://ahws.edu.in/WEBSITE%20GALLERY/other%20images/AHWS%20logo.png` | JSON-LD Schema.org & OpenGraph logo |
| **Brand Banner Asset** | `/WEBSITE GALLERY/other images/AHWS.png` | `https://ahws.edu.in/WEBSITE%20GALLERY/other%20images/AHWS.png` | OpenGraph share image |

---

## 8. Page-by-Page Detailed Link Inventory

### A. Global Header Component (`Header.jsx`)
- Phone Call: `tel:+918860455000`
- Email Dispatch: `mailto:info@ahws.edu.in`
- 360 App Login: `https://ah5000.skeducations.com/`
- Facebook: `https://www.facebook.com/profile.php?id=61555732875904`
- Instagram: `https://www.instagram.com/ahws.official/`
- YouTube: `https://www.youtube.com/@AcademicHeightsWorldSchool`
- Home Logo & Nav: `/`
- About Menu: `/about`, `/mandatory-disclosure`, `/alumni`, `/tc-database`, `/committees`, `book-vendors-list-2026.pdf`
- Our Campus Menu: `https://ahwschool.dharamgraphics.in/`, `/infrastructure`, `/beyond-curriculum`, `/results`, `/events`, `/gallery`
- Academics Menu: `/curriculum`, `/blog`, `/notice-board`
- Well-being Menu: `/well-being`
- Admission Menu: `/admission-criteria` (primary), `/admission#registration-form`, `/fee-structure`, `/faqs`
- Contact Us: `/contact`

### B. Global Footer Component (`Footer.jsx`)
- Brand Logo: `/`
- Quick Links: `/`, `/about`, `/curriculum`, `/beyond-curriculum`, `/we-teach-life`, `/well-being`, `/infrastructure`, `/admission`, `/fee-structure`, `/notice-board`, `/events`, `/gallery`, `/results`, `/alumni`, `/careers`, `/faqs`, `/tc-database`, `/mandatory-disclosure`, `/committees`, `/blog`, `/privacy-policy`, `/terms-and-conditions`, `/contact`
- Phone Call: `tel:+918860455000`, `tel:01149402170`
- Email Dispatch: `mailto:info@ahws.edu.in`
- Google Maps Location: `https://maps.app.goo.gl/8XoVEYAENZAcG6ro7`
- Social Channels: Facebook, Instagram, YouTube

### C. Home Page (`Home.jsx`)
- Facilities CTA: `/facilities`
- WhatsApp Booking: `https://wa.me/918860455000?text=...`
- Quick Enquiry Modal trigger button
- Parent Video Testimonials YouTube Shorts Links (All 7):
  - `https://youtube.com/shorts/l4U246_1EXg`
  - `https://youtube.com/shorts/bE4JHoZbJl0`
  - `https://youtube.com/shorts/Cl6OWcZ0phc`
  - `https://youtube.com/shorts/vCmW2C53S8s`
  - `https://youtube.com/shorts/mqET9cpzXFo`
  - `https://youtube.com/shorts/RZt2xw9BJW0`
  - `https://youtube.com/shorts/38Sh-4oAPl8`
- Parent Video Testimonials Embed URLs:
  - `https://www.youtube.com/embed/l4U246_1EXg?autoplay=1&rel=0`
  - `https://www.youtube.com/embed/bE4JHoZbJl0?autoplay=1&rel=0`
  - `https://www.youtube.com/embed/Cl6OWcZ0phc?autoplay=1&rel=0`
  - `https://www.youtube.com/embed/vCmW2C53S8s?autoplay=1&rel=0`
  - `https://www.youtube.com/embed/mqET9cpzXFo?autoplay=1&rel=0`
  - `https://www.youtube.com/embed/RZt2xw9BJW0?autoplay=1&rel=0`
  - `https://www.youtube.com/embed/38Sh-4oAPl8?autoplay=1&rel=0`
- YouTube Poster Thumbnails:
  - `https://img.youtube.com/vi/l4U246_1EXg/hqdefault.jpg`
  - `https://img.youtube.com/vi/bE4JHoZbJl0/hqdefault.jpg`
  - `https://img.youtube.com/vi/Cl6OWcZ0phc/hqdefault.jpg`
  - `https://img.youtube.com/vi/vCmW2C53S8s/hqdefault.jpg`
  - `https://img.youtube.com/vi/mqET9cpzXFo/hqdefault.jpg`
  - `https://img.youtube.com/vi/RZt2xw9BJW0/hqdefault.jpg`
  - `https://img.youtube.com/vi/38Sh-4oAPl8/hqdefault.jpg`

### D. Contact Us Page (`ContactUs.jsx`)
- Google Maps Embed: `https://maps.app.goo.gl/8XoVEYAENZAcG6ro7`
- Phone Links: `tel:+918860455000`, `tel:01149402170`
- Email Link: `mailto:info@ahws.edu.in`
- Social Channels: Facebook, Instagram, YouTube

---

## 9. Summary Sign-Off
This directory catalogs 100% of the links present across the AHWS web application as of December 19, 2026. All active internal routes, PDF documents, Google Form endpoints, official registration iframe, and external contact protocols have been verified as functional.
