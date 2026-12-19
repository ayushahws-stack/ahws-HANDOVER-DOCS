# AHWS Site Architecture, Forms & URL Routing Guide

> **Document Status:** `RESOLVED & VERIFIED`  
> **Last Updated:** November 4, 2026  
> **Target Environment:** WordPress / Elementor CMS  
> **Academic Session:** 2027-28  
> **CBSE Affiliation No:** 2730105 | **School Code:** 85200  

---

## 1. SEO Permalinks & Clean URL Architecture

To preserve search engine visibility, guarantee backlink preservation, and eliminate 404 errors, the WordPress developer **MUST** configure permalinks using the **Post name** structure (`/%postname%/`) under **Settings > Permalinks**.

### Complete Permalinks Matrix (All 24 Active Production Routes)

| URL Slug | Target Page Title | Parent / Section | Purpose & Notes | Status |
|:---|:---|:---|:---|:---:|
| `/` | Home | Root | Hero video, 2027-28 enquiry form, trust strip, 7 YouTube Shorts, campus visit CTA | `ACTIVE` |
| `/about` | About Us | About Us | Heritage, leadership messages, 360° app overview, counselling | `ACTIVE` |
| `/curriculum` | Curriculum & Academics | Academics | SPROUT pedagogy, stages, syllabus & academic planner PDFs | `ACTIVE` |
| `/academics` | Academics (Alias) | Academics | Alias route redirecting to `/curriculum` | `ACTIVE` |
| `/beyond-curriculum` | Beyond Curriculum | Academics | Wordsworth lab, sports academy, Decode Startup initiative | `ACTIVE` |
| `/we-teach-life` | We Teach Life | Academics | Value-based education, life skills, gratitude curriculum | `ACTIVE` |
| `/well-being` | Well-Being & Student Care | Well-Being | Dedicated mental wellness, mentor-mentee, in-house counselors | `ACTIVE` |
| `/results` | Results & Achievements | Academics | Verified Class X & XII CBSE Board Toppers & 3-year gazette | `ACTIVE` |
| `/admission` | Admission Process | Admission | 6-step roadmap, Session 2027-28 enquiry form, age criteria | `ACTIVE` |
| `/fee-structure` | Fee Structure | Admission | Transparent fee slabs, payment terms, transport charges | `ACTIVE` |
| `/tc-database` | TC Database | About Us | Searchable Transfer Certificate verification & PDF download | `ACTIVE` |
| `/infrastructure` | Campus Infrastructure | Our Campus | Smart classrooms, science & robotics labs, sports arena, library | `ACTIVE` |
| `/facilities` | Facilities (Alias) | Our Campus | Alias route redirecting to `/infrastructure` | `ACTIVE` |
| `/gallery` | Campus Gallery | Our Campus | Filterable photo and video gallery, student achievers | `ACTIVE` |
| `/campus` | Campus (Alias) | Our Campus | Alias route redirecting to `/gallery` | `ACTIVE` |
| `/blog` | School Blogs | Our Campus | Articles, pedagogical insights, campus activities | `ACTIVE` |
| `/events` | News & Events | Our Campus | Inter-school competitions, annual awards, celebrations | `ACTIVE` |
| `/notice-board` | Notice Board | Our Campus | Active administrative circulars, exam dates, vacation guides | `ACTIVE` |
| `/mandatory-disclosure` | Mandatory Disclosure | About Us | CBSE Appendix IX mandatory public disclosures & 30 official PDFs | `ACTIVE` |
| `/committees` | Safety & Committees | About Us | POCSO, Anti-Bullying, Internal Complaints, SMC, PTA | `ACTIVE` |
| `/faqs` | Frequently Asked Questions | Support | Dedicated standalone accordion FAQ page linked in footer | `ACTIVE` |
| `/careers` | Careers & Job Openings | Portals | Job listings and faculty application form with CV upload | `ACTIVE` |
| `/privacy-policy` | Privacy Policy | Legal | Data collection, student privacy, website analytics, grievance info | `ACTIVE` |
| `/terms-and-conditions` | Terms & Conditions | Legal | Admissions rules, fee regulations, code of conduct, jurisdiction | `ACTIVE` |
| `/contact` | Contact Us | Connect | Interactive Google Map, campus address, telephone lines, inquiry form | `ACTIVE` |

---

## 2. Navigation Menu Tree Structure

Configure WordPress Menus (**Appearance > Menus**) to match this exact primary navigation structure with dropdowns and anchor targets.

### Primary Header Navigation

* **HOME** (`/`)
    * World-Class Facilities (`/#facilities`)
    * Why Join AHWS? (`/#why-join`)
    * Uniqueness Defined (`/#uniqueness`)
    * A Day at AHWS (`/#day-at-ahws`)
    * Parent Testimonials (`/#testimonials`)
    * Campus Gallery (`/#gallery-preview`)
* **ABOUT US** (`/about`)
    * Vision & Leadership (`/about#leadership`)
    * Our Journey (`/about#journey`)
    * Why Choose AHWS (`/about#why-ahws`)
    * 360° App (`/about#app`)
    * Counselling (`/about#counselling`)
    * TC Database (`/tc-database`)
    * Safety & Committees (`/committees`)
    * Mandatory Disclosure (`/mandatory-disclosure`)
    * Alumni (`/alumni`)
* **ACADEMICS** (`/curriculum`)
    * Curriculum (`/curriculum`)
        * SPROUT Curriculum (`/curriculum#sprout-curriculum`)
        * Academic Stages (`/curriculum#academic-stages`)
        * Pedagogy (`/curriculum#pedagogy`)
        * Examinations (`/curriculum#examination`)
        * Textbooks (`/curriculum#textbooks`)
    * Beyond Curriculum (`/beyond-curriculum`)
        * SPROUT Pillars (`/beyond-curriculum#sprout-pillars`)
        * Special Programs (`/beyond-curriculum#programs`)
        * Sports (`/beyond-curriculum#sports`)
    * We Teach Life (`/we-teach-life`)
        * Community (`/we-teach-life#community`)
        * Life Skills (`/we-teach-life#skills`)
        * Gratitude (`/we-teach-life#gratitude`)
    * Results & Achievements (`/results`)
* **WELL-BEING** (`/well-being`)
    * Overview (`/well-being#overview`)
    * Mentor-Mentee (`/well-being#mentor-mentee`)
    * Life Skills (`/well-being#life-skills`)
    * Counselling Team (`/well-being#counselling-team`)
* **ADMISSION** (`/admission`) - *Session 2027-28*
    * Admission Process (`/admission`)
        * Enquiry Form (`/admission#admission-journey`)
        * Age Criteria (`/admission#age-criteria`)
        * 6-Step Process (`/admission#admission-process`)
        * Transport (`/admission#transport`)
        * Documents (`/admission#documents`)
        * FAQs (`/admission#faq`)
    * Fee Structure (`/fee-structure`)
* **OUR CAMPUS** (`/gallery`)
    * Gallery (`/gallery`)
    * Infrastructure (`/infrastructure`)
    * School Blogs (`/blog`)
    * News & Events (`/events`)
    * Notice Board (`/notice-board`)
* **CONTACT US** (`/contact`)

---

## 3. Form Field Schemas & Validation Rules

Assign the `.ahws-form` class to form containers to inherit standardized typography, field shadows, and responsive margins.

### A. Admission Enquiry Form (Hero Banner & Admission Page)
*Updated for Academic Session 2027-28.*

| Field Label | Field Type | Validation Rules | Placeholder / Options |
|:---|:---|:---|:---|
| **Parent's Name** | Text | Required, Min 2 chars | "Enter your full name" |
| **Phone Number** | Tel / Number | Required, Exactly 10 digits | "10-digit mobile number" |
| **Class Applied For** | Dropdown / Select | Required | Pre-Nursery through Class XII |
| **Email Address** | Email | Optional, Valid email format | "Enter email address (optional)" |
| **Submit Button** | Submit | - | "Submit Enquiry" / "Apply for 2027-28" |

### B. Campus Visit Booking Modal Form
*Embedded in Homepage Campus Visit CTA modal. Directly initiates WhatsApp tour booking.*

| Field Label | Field Type | Validation Rules | Target Output |
|:---|:---|:---|:---|
| **Parent's Name** | Text | Required | Injected into WhatsApp message string |
| **Phone Number** | Tel | Required, 10 digits | Injected into WhatsApp message string |
| **Child's Grade** | Text / Select | Required | Class applied for |
| **Preferred Visit Date** | Date Picker | Required, Future dates only | Selected date string |
| **Action Handler** | Button Submit | Triggers WhatsApp redirect | `https://wa.me/918860455000?text=[EncodedDetails]` |

### C. Careers & Faculty Application Form
*Located on `/careers`.*

| Field Label | Field Type | Validation Rules | Placeholder / Options |
|:---|:---|:---|:---|
| **Full Name** | Text | Required | "Your Full Name" |
| **Email Address** | Email | Required, Valid email | "your.email@example.com" |
| **Phone Number** | Tel | Required, 10 digits | "10-digit mobile number" |
| **Position Applied For** | Dropdown | Required | PGT, TGT, PRT, Pre-Primary, Sports Coach, Admin Staff |
| **Upload Resume / CV** | File Upload | Required, Allowed: `.pdf, .doc, .docx`, Max: 5MB | - |
| **Submit Button** | Submit | - | "Submit Application" |

### D. Contact Us Inquiry Form
*Located on `/contact`.*

| Field Label | Field Type | Validation Rules | Placeholder |
|:---|:---|:---|:---|
| **Full Name** | Text | Required | "Your Name" |
| **Email Address** | Email | Required | "Your Email" |
| **Phone Number** | Tel | Required, 10 digits | "Your Mobile Number" |
| **Subject** | Text | Required | "Subject of your message" |
| **Message** | Textarea | Required, Min 10 chars | "Write your message here..." |
| **Submit Button** | Submit | - | "Send Message" |

---

## 4. Footer Navigation Structure

The global footer contains three structured link columns, legal links, and school contact information:

### Column 1: Quick Links
* **Home:** `/`
* **About Us:** `/about`
* **Academics:** `/academics` (or `/curriculum`)
* **Admission:** `/admission`
* **Fee Structure:** `/fee-structure`
* **Gallery:** `/gallery`
* **Events:** `/events`
* **Results:** `/results`
* **Alumni:** `/alumni`
* **Mandatory Disclosure:** `/mandatory-disclosure`
* **FAQs:** `/faqs`
* **Contact Us:** `/contact`

### Column 2: Portals & Legal
* **360° App Login:** `https://ah5000.skeducations.com/` *(Target: `_blank`)*
* **Careers / Jobs:** `/careers`
* **Privacy Policy:** `/privacy-policy`
* **Terms & Conditions:** `/terms-and-conditions`

### Column 3: Reach Us
* **Address:** SD - QD Block, Near TV Tower, Opposite Metro Pillar No: 319, Pitampura, Delhi - 110034  
    *(Google Maps URL: `https://maps.app.goo.gl/8XoVEYAENZAcG6ro7`)*
* **Telephone:** `+91 8860455000` | `011-49402170`
* **Email:** `info@ahws.edu.in`
* **Social Channels:** Facebook, Instagram, YouTube

---

## 5. Technical Implementation & Verification Checklist

| Architectural Requirement | Specification | Verification Date | Status |
|:---|:---|:---|:---:|
| **Session Year Compliance** | Globally updated to 2027-28 across UI and schemas | November 4, 2026 | `ACTIVE` |
| **All 7 YouTube Shorts** | 3+3+1 centered grid with 9:16 vertical modal | November 4, 2026 | `ACTIVE` |
| **TC Database Route** | Dedicated `/tc-database` route and search engine | November 4, 2026 | `ACTIVE` |
| **Verified Board Toppers** | Real Class XII & X toppers listed in `/results` | November 4, 2026 | `ACTIVE` |
| **Homepage Trust Strip** | 6 Authority metrics below Hero Video | November 4, 2026 | `ACTIVE` |
| **Campus Visit CTA** | Modal dialog with WhatsApp integration | November 4, 2026 | `ACTIVE` |
| **Dedicated FAQ Page** | Accordion page on `/faqs` linked in footer | November 4, 2026 | `ACTIVE` |
| **Legal Compliance Pages** | Standalone `/privacy-policy` & `/terms-and-conditions` | November 4, 2026 | `ACTIVE` |
| **Zero 404 Document Links** | All 30 PDF assets verified in media distribution | November 4, 2026 | `ACTIVE` |
| **Clean Permalinks** | 24 routes mapped to Post name (`/%postname%/`) | November 4, 2026 | `ACTIVE` |
