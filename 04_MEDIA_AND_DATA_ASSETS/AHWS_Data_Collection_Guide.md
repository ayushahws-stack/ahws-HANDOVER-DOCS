# Academic Heights World School (AHWS) - Data Collection & Media Asset Guide

> **Document Version:** 4.0  
> **Audit & Optimization Date:** September 30, 2026  
> **Academic Session:** 2027-28  
> **Audience:** School Leadership, Department Coordinators, Media Production Team, Web Development Team  
> **Status:** Audited & Updated against Live Codebase (`01_WEBSITE_SOURCE`)

---

## Executive Status Summary (As of September 30, 2026)

This guide specifies the content, format, specifications, and assigned responsibilities for all media assets, official documents, written copy, and technical integrations required for the AHWS website.

As of **September 30, 2026**, major technical and content milestones have been resolved and implemented in the live production codebase:

* ** Real Class XII Board Toppers Deployed:** Template dummy names in `src/pages/Results.jsx` have been replaced with verified official toppers:
  * **1st Rank:** Utsav Jain (97.6% Aggregate; 96% Economics, 93% Accountancy)
  * **2nd Rank:** Darsh Sanoria (96.8% Aggregate; 95% Business Studies, 92% Accountancy)
  * **3rd Rank:** Harshad Mahor (96.2% Aggregate; 92% Business Studies, 91% Physical Education)
  * Accompanied by official 3-Year CBSE Board Exam Result PDF link.
* ** Interactive Campus Visit CTA & WhatsApp Flow:** Implemented interactive modal component (`CampusVisitCTA.jsx`) with dynamic date picker, parent details, grade selection, and prefilled instant WhatsApp booking dispatch to official school line `+91 8860455000`.
* ** Staff & Faculty Documents Linked:** Physical PDF rosters (`STAFF DETAILS PGT.pdf`, `STAFF DETAILS TGT.pdf`, `STAFF DETAILS PRT.pdf`) housed in `public/documents/mandatory-disclosure/` are verified and connected to mandatory disclosure records.
* ** Academic Session Updated to 2027-28:** Global synchronization across all titles, headers, meta tags, enquiry forms, and admission circulars from 2026-27 to **2027-28**.
* ** Dedicated Parent FAQ Page (`/faqs`):** Standalone page deployed with 13 comprehensive accordion Q&A pairs covering boards, age criteria, timings, transport, curriculum, and admissions.
* ** Homepage Trust Strip:** High-contrast navy-blue trust strip deployed below the hero banner featuring verified school metrics: CBSE Affiliation #2730105, 150+ CCTV cameras, 6,000+ library books, 9 competitive sports, and 100% CBSE pass rate.

---

## Summary Status Dashboard

| Asset Category | Total Items | Completed / Live | In Progress / Partial | Pending School Admin |
| :--- | :---: | :---: | :---: | :---: |
| **1. Media (Images & Videos)** | 10 | 7 | 2 | 1 (Virtual Tour) |
| **2. Written Content & Copy** | 12 | 12 | 0 | 0 |
| **3. Official Documents & PDFs** | 10 | 8 | 0 | 2 (Magazine & Bulletin) |
| **4. Forms & Integrations** | 6 | 5 | 0 | 1 (Linktree QR) |
| **5. Management Action Items** | 6 | 5 | 1 | 0 |
| **Total** | **44** | **37 (84%)** | **3 (7%)** | **4 (9%)** |

---

## 1. MEDIA REQUIREMENTS (Images & Videos)

### A. Home Page Landing Video
* **Purpose:** High-impact background visual header at the top of the homepage.
* **Format:** MP4 format (under 15MB) or unlisted YouTube link.
* **Duration:** 15 to 30 seconds maximum (seamless infinite loop).
* **Specifications:** 1080p (1920x1080) landscape, 30fps or 60fps, no audio required (plays muted via HTML5 video tag).
* **Content:** Cinematic drone and gimbal footage of campus architecture, smart classrooms, science/robotics labs, athletic fields, and vibrant student activity.
* **Current Status:** **IN PROGRESS** - Production codebase contains high-resolution campus photography and fallback video loop; final 4K campus drone cut to be delivered by Media Team.

### B. "Life at AHWS" / Staff Video
* **Assigned To:** Saurabh Sir & Media Team
* **Purpose:** Showcase faculty camaraderie, progressive pedagogy, and student mentorship for prospective parents and career applicants.
* **Format:** MP4 or YouTube embed link.
* **Duration:** 1 to 2 minutes.
* **Content:** Candid teacher-student interactions, lab experiments, collaborative lesson planning, and brief faculty soundbites.
* **Current Status:** **PARTIAL** - Staff training narrative collected (`TRAINING SESSION WRITE UP FOR WEBSITE.pdf`); video recording session scheduled by school admin.

### C. The 5 Core Visual Banners
* **Assigned To:** Graphic Design Team
* **Purpose:** Primary visual banners for Hero slider, SPROUT framework, and experiential learning showcases.
* **Format:** High-resolution JPG or WebP (under 400KB per image).
* **Dimensions:** 1920x1080 px (Desktop) and 800x800 px (Mobile square crop).
* **Color Palette:** AHWS Royal Navy (`#002147` / `#1B2A4A`) and Heritage Gold (`#FFC700` / `#D4AF37`).
* **Themes:**
  1. *Experiential Learning:* Sense / Touch / Smell exploration.
  2. *Innovation & STEAM:* Robotics, 3D printing, and Coding.
  3. *Holistic Sports:* 9 competitive sports arena.
  4. *Neoteric Academics:* Inquiry-Based Learning & Project-Based Learning.
  5. *Values & Wellbeing:* Mindfulness, life skills, and counselor support.
* **Current Status:** **COMPLETED** - Authentic high-resolution graphic banners and real student imagery deployed across all core pages.

### D. Event Gallery Photography
* **Assigned To:** Dr. Rekha & Media Team
* **Purpose:** Populate dynamic Gallery, Events, and Blog sections.
* **Format:** Web-optimized JPG/WebP (under 500KB each), minimum 1600px width.
* **Content:** Curated photo packages (5-10 photos per event) across the 58 documented school calendar events:
  * Annual Day & Cultural Celebrations
  * Annual Sports Meet & Inter-House Tournaments
  * Science, STEAM & Innovation Exhibitions
  * Investiture Ceremony & Model United Nations (MUN)
* **Current Status:** **COMPLETED** - Over 510 authentic AHWS photographs integrated into `public/WEBSITE GALLERY/` categorized across school events and infrastructure.

### E. Official Accreditation & Partnership Crests
* **Assigned To:** IT & Media Team
* **Purpose:** Establish brand authority and institutional credibility.
* **Format:** High-resolution PNG with transparent backgrounds.
* **Required Assets:**
  * CBSE Affiliation Crest (#2730105)
  * United Nations Sustainable Development Goals (SDG) Badges
  * Rishihood University Higher Education Pathway Crest
  * ISO 9001:2015 Quality Management Certification Seal
* **Current Status:** **COMPLETED** - Verified affiliation crests and accreditation badges embedded in header, footer, and trust strip.

### Media Requirements Checklist Table

| Item ID | Media Asset | Specs / Format | Assigned Personnel | Codebase Status | Live Verification |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **MED-01** | Homepage Hero Video | 1080p MP4 / YouTube Loop (15-30s) | Media Team | In Progress | Fallback loop active in `Home.jsx` |
| **MED-02** | Staff & Life at AHWS Video | 1080p MP4 (1-2 min) | Saurabh Sir | Partial | Script & narrative ready; filming pending |
| **MED-03** | 5 Core Brand Banners | 1920x1080 & 800x800 WebP | Graphic Design | COMPLETED | Deployed across Hero & Academics |
| **MED-04** | 58-Event Gallery Photos | JPG / WebP (<500KB) | Dr. Rekha / IT | COMPLETED | 510+ authentic photos in `WEBSITE GALLERY` |
| **MED-05** | Affiliation & Partner Logos | Transparent PNG | Media Team | COMPLETED | Rendered in Trust Strip & Footer |
| **MED-06** | Leadership Portraits (3 Leaders) | Studio Portrait JPG | Management | COMPLETED | Rendered on About & Leadership pages |
| **MED-07** | Infrastructure Facilities | Wide Landscape (16:9) | Media Team | COMPLETED | 12 facilities active on Infrastructure page |
| **MED-08** | Class XII Toppers Banner | 16:9 Graphic Banner | Media Team | COMPLETED | Linked in `Results.jsx` (`12 th topper .png`) |
| **MED-09** | Sprouts Curriculum Graphic | Vector SVG / Transparent PNG | Graphic Design | COMPLETED | Embedded in `Curriculum.jsx` |
| **MED-10** | 360° Virtual Campus Tour | Matterport / WebGL Panoramas | Management | Pending | Awaiting school vendor procurement |

---

## 2. WRITTEN CONTENT & COPY

### A. Foundational / Pre-Primary Curriculum ("SPROUT")
* **Assigned To:** Manpreet Mam & Early Childhood Team
* **Length:** 250-350 words.
* **Scope:** 
  * Pedagogical breakdown of the SPROUT framework across the 7 experiential learning layers.
  * Integration with National Education Policy (NEP 2020) and National Curriculum Framework (NCF 2023) for Foundational Stage (Ages 3-8 / Balvatika 1-3 & Classes 1-2).
  * Daily student routine: sensory play, phonics, gross/fine motor activities, and safe, nurturing environments.
* **Current Status:** **COMPLETED** - SPROUT framework and Balvatika narrative fully published on `Curriculum.jsx` and `About.jsx`.

### B. Pedagogy & Neoteric Learning Framework
* **Assigned To:** Dr. Rashmi Mam & Manpreet Mam
* **Length:** 350-450 words.
* **Key Concepts Covered:**
  * **IBL (Inquiry-Based Learning):** Question-driven exploration encouraging student curiosity.
  * **PBL (Project-Based Learning):** Real-world challenge solving and interdisciplinary capstones.
  * **STEAM & Education 4.0:** AI literacy, robotics integration, 3D visualization, and digital fluency.
  * **Multiple Intelligences (Howard Gardner):** Differentiated learning tailored to linguistic, spatial, musical, kinesthetic, and interpersonal aptitudes.
  * **Mandatory Tone Keywords:** *"Modern, innovative, up-to-date educational approach"*, *"Towards immersive experience"*, *"Student-centric approach"*.
* **Current Status:** **COMPLETED** - Published in full on `Curriculum.jsx` and `Academics` modules.

### C. Parent Voices & Testimonials (YouTube Shorts Video Testimonials)
* **Assigned To:** Saurabh Sir & Admissions Office
* **Format:** Authentic parent-recorded YouTube Shorts vertical video testimonials + curated quotes.
* **Quantity:** 7 verified parent-recorded YouTube Shorts testimonials (`l4U246_1EXg`, `bE4JHoZbJl0`, `Cl6OWcZ0phc`, `vCmW2C53S8s`, `mqET9cpzXFo`, `RZt2xw9BJW0`, `38Sh-4oAPl8`).
* **Current Status:** **COMPLETED** - All 7 authentic YouTube Shorts reviews integrated into interactive video cards with custom lightbox modal player on Home page (`Home.jsx`).

### D. Parent Admissions FAQs
* **Assigned To:** Admissions Office & Editorial Team
* **Scope:** 13 direct, factual questions addressing common parent inquiries:
  1. School affiliation and board (CBSE Affiliation #2730105).
  2. School location and campus accessibility (SD-QD Block, Pitampura).
  3. Classes open for admission for **Session 2027-28** (Pre-School / Nursery to Class XI).
  4. Step-by-step admission process (Enquiry → Interaction / Campus Tour → Verification → Enrollment).
  5. Age criteria as of March 31, 2027.
  6. Transparent fee structure policy.
  7. GPS-enabled AC school transport and route coverage across North & West Delhi.
  8. Sports facilities and 9 competitive disciplines.
  9. Co-curricular clubs, robotics, and performing arts.
  10. Experiential learning and STEAM pedagogy.
  11. Student wellbeing, certified counselor support, and special educator provision.
  12. Competency-based assessments per CBSE / NEP guidelines.
  13. How to schedule a personalized campus tour.
* **Current Status:** **COMPLETED** - Dedicated standalone page `/faqs` implemented with responsive accordion component and linked directly in the global site footer.

### E. Staff Work Culture & Careers Narrative
* **Assigned To:** Saurabh Sir & HR
* **Purpose:** Professional write-up accompanying the online teacher application portal.
* **Tone:** Professional, inspiring, and focused on faculty development, continuous ICT workshops, competitive compensation, and collaborative school culture.
* **Current Status:** **COMPLETED** - Refined professional text deployed on `Careers.jsx`.

### F. Official Leadership Welcome Messages
* **Assigned To:** School Leadership
* **Scope:** Individual desk messages articulating institutional vision:
  * **Director's Message:** Mrs. Rosy Ahuja
  * **Principal's Message:** Mrs. Rachna Anand (M.Sc., M.Ed.)
  * **Associate Director's Message:** Mr. Harish Nagpal
* **Current Status:** **COMPLETED** - All three verified welcome messages published on `About.jsx`.

---

## 3. OFFICIAL DOCUMENTS, CBSE DISCLOSURES & STAFF PDFs

All school documents and regulatory PDFs have been organized, verified for non-empty content, and placed in `public/documents/common/` to ensure zero broken links (404 errors) across the site.

### A. Academic & Calendar Documents
1. **Annual Academic Planner (Session 2027-28):** Contains 20 declared gazetted holidays, term exam schedules, and PTM dates.
   * *File Location:* `public/documents/academics/Academic Planner (2026-27).pdf`
   * *Linked In:* `NoticeBoard.jsx`, `Curriculum.jsx`, `MandatoryDisclosure.jsx`
2. **Comprehensive Syllabus Document (Classes I-XII):** Complete subject-wise curriculum.
   * *File Location:* `public/documents/academics/HVM Syllabus Class 1-12- 2026-27.pdf`
   * *Linked In:* `Curriculum.jsx`
3. **Admission Application & Offline Enquiry Form:**
   * *File Location:* `public/documents/common/Enquiry form -AHWS FINAL.pdf` & `AHWS_Admission_Application_Form.pdf`
   * *Linked In:* `Admission.jsx`, `About.jsx`

### B. Mandatory Disclosures (CBSE SARAS Compliance)
Under CBSE Bye-Laws, the school must maintain accessible, public digital copies of all affiliation and safety certificates:

1. **CBSE Affiliation & Upgradation Letter (Valid up to 2030):**
   * *File:* `public/documents/mandatory-disclosure/affililation letter upto 2030.pdf`
2. **Society Registration Certificate:**
   * *File:* `public/documents/mandatory-disclosure/society registration.jpg`
3. **State Government No Objection Certificate (NOC):**
   * *File:* `public/documents/mandatory-disclosure/copy of NOCissued by state govt.jpg`
4. **Recognition Certificate under RTE Act, 2009:**
   * *File:* `public/documents/mandatory-disclosure/recognition letters.pdf`
5. **National Building Code Building Safety Certificate:**
   * *File:* `public/documents/mandatory-disclosure/Building Safety Certificate.pdf`
6. **Fire Safety Certificate from Competent Authority:**
   * *File:* `public/documents/mandatory-disclosure/Fire certificate.pdf`
7. **DEO Self-Certification / SARAS Format:**
   * *File:* `public/documents/mandatory-disclosure/Circular01_2026639038229508601060 mandatory disclosure format.pdf`
8. **Water, Health & Sanitation Certificates:**
   * *Files:* `Health Certificate.pdf` & `water report.pdf`
9. **Official Fee Structure:**
   * *File:* `public/documents/mandatory-disclosure/Fee structure- Mandatory Disclosure.pdf`
10. **School Management Committee (SMC) Member Roster:**
    * *File:* `public/documents/mandatory-disclosure/List of SMC.pdf`
11. **Parents Teachers Association (PTA) Member Roster:**
    * *File:* `public/documents/mandatory-disclosure/List of PTA MEMBERS.pdf`
12. **Official 3-Year CBSE Board Examination Results:**
    * *File:* `public/documents/mandatory-disclosure/last three years cbse result.pdf`
    * *Linked In:* `MandatoryDisclosure.jsx` and `Results.jsx`
13. **Teaching Staff Rosters (PGT / TGT / PRT):**
    * *Files:* `STAFF DETAILS PGT.pdf`, `STAFF DETAILS TGT.pdf`, `STAFF DETAILS PRT.pdf`
    * *Details:* 25 Teaching staff (11 PGT, 5 TGT, 9 PRT; 1.5 teacher-section ratio; Special Educator Mr. Puneet; Wellness Counsellor Dr. Rashmi Singh Bajaj).
    * *Current Status:* **COMPLETED & LINKED**

### Official Documents Verification Checklist

| S.No. | Document Title | Target File Path in Repository | Button / Link Placement | Audit Status |
| :---: | :--- | :--- | :--- | :---: |
| 1 | Affiliation Letter (up to 2030) | `public/documents/mandatory-disclosure/affililation letter upto 2030.pdf` | Mandatory Disclosure Page | COMPLETED |
| 2 | Society Registration | `public/documents/mandatory-disclosure/society registration.jpg` | Mandatory Disclosure Page | COMPLETED |
| 3 | State Govt NOC | `public/documents/mandatory-disclosure/copy of NOCissued by state govt.jpg` | Mandatory Disclosure Page | COMPLETED |
| 4 | RTE Recognition Letter | `public/documents/mandatory-disclosure/recognition letters.pdf` | Mandatory Disclosure Page | COMPLETED |
| 5 | Building Safety Certificate | `public/documents/mandatory-disclosure/Building Safety Certificate.pdf` | Mandatory Disclosure Page | COMPLETED |
| 6 | Fire Safety Certificate | `public/documents/mandatory-disclosure/Fire certificate.pdf` | Mandatory Disclosure Page | COMPLETED |
| 7 | DEO SARAS Mandatory Format | `public/documents/mandatory-disclosure/Circular01_2026639038229508601060 mandatory disclosure format.pdf` | Mandatory Disclosure Page | COMPLETED |
| 8 | Health & Sanitation Reports | `public/documents/mandatory-disclosure/Health Certificate.pdf` & `water report.pdf` | Mandatory Disclosure Page | COMPLETED |
| 9 | Official Fee Schedule | `public/documents/mandatory-disclosure/Fee structure- Mandatory Disclosure.pdf` | Mandatory Disclosure & Admission | COMPLETED |
| 10 | Academic Planner & Calendar | `public/documents/academics/Academic Planner (2026-27).pdf` | NoticeBoard & Academics | COMPLETED |
| 11 | School Management Committee | `public/documents/mandatory-disclosure/List of SMC.pdf` | Mandatory Disclosure Page | COMPLETED |
| 12 | PTA Member List | `public/documents/mandatory-disclosure/List of PTA MEMBERS.pdf` | Mandatory Disclosure Page | COMPLETED |
| 13 | 3-Year CBSE Results Record | `public/documents/mandatory-disclosure/last three years cbse result.pdf` | Results.jsx & Disclosures | COMPLETED |
| 14 | Staff Roster (PGT / TGT / PRT) | `public/documents/mandatory-disclosure/STAFF DETAILS PGT.pdf` (+TGT/+PRT) | Mandatory Disclosure Section D | COMPLETED |
| 15 | Offline Admission Form | `public/documents/common/Enquiry form -AHWS FINAL.pdf` | Admissions Download Center | COMPLETED |
| 16 | Annual School Magazine | `public/documents/common/AHWS Magazine 2027-28.pdf` | Academics Download Center | Pending School Issue |
| 17 | School Bulletin Issue | `public/documents/common/AHWS Bulletin 2027-28.pdf` | NoticeBoard Downloads | Pending School Issue |

---

## 4. INTERACTIVE FORMS & TECHNICAL INTEGRATIONS

### A. "Book a Campus Visit" Modal & WhatsApp Dispatch Flow
* **Objective:** Serve as the primary, friction-free conversion funnel for visiting parents.
* **Component Architecture:** Standalone React component `CampusVisitCTA.jsx` styled via `CampusVisitCTA.css`.
* **Form Fields Collected:**
  1. Parent's Full Name (Required text)
  2. 10-Digit Mobile Number (Required telephone with regex validation)
  3. Child's Grade/Class (Dropdown: Nursery, Kindergarten, Classes 1 through 12)
  4. Preferred Visit Date (Interactive date picker restricting past dates)
* **Conversion Action:** Submitting triggers a formatted, URI-encoded WhatsApp message directly dispatched to the official school admissions number `+91 8860455000`:
  ```
  Hello Academic Heights World School, I would like to book a campus visit.

  *Booking Details:*
  Parent Name: [Parent Name]
  Phone: [Phone Number]
  Child's Grade: [Grade]
  Preferred Date: [Selected Date]
  ```
* **Current Status:** **COMPLETED & TESTED** - Live on Home and Admission pages.

### B. Online Teacher Career Application Form
* **Component:** `src/pages/Careers.jsx`
* **Form Fields:** Applicant Full Name, Phone, Email, Position Applied For (Teaching, Administrative, Sports Coach, Support Staff), Highest Qualification, Years of Experience, and Resume Upload (`.pdf`, `.doc`, `.docx`).
* **Current Status:** **COMPLETED** - Interactive front-end form validation live on `/careers`.

### C. Digital Admission Enquiry & Floating Widget
* **Components:** `src/components/FloatingEnquiry.jsx` & `src/pages/Admission.jsx`
* **Features:**
  * Persistent quick-enquiry drawer with automated WhatsApp routing.
  * Direct one-click WhatsApp chat button (`WhatsAppWidget.jsx`) pinned to the bottom-right viewport.
* **Current Status:** **COMPLETED** - Operational across all desktop and mobile screens.

### D. Alumni Registration & Network Form
* **Component:** `src/pages/Alumni.jsx`
* **Fields:** Full Name, Graduation Batch, Contact Number, Email Address, Higher Education Institution / Current Employer, Current Designation, City of Residence.
* **Current Status:** **COMPLETED** - Interactive form with validation live on `/alumni`.

### E. Transfer Certificate (TC) Search Engine
* **Component:** `src/pages/TCDatabase.jsx`
* **Route:** `/tc-database` in `App.jsx`
* **Functionality:** Real-time search by Admission Number or Student Name with instant status verification for parent and regulatory compliance.
* **Current Status:** **COMPLETED** - Routed and linked in main navigation.

---

## 5. MANAGEMENT DIRECTIVES & ACTION ITEMS

| Directive | Origin / Requirement | Resolution & Current Status | Action Needed by School Staff |
| :--- | :--- | :--- | :--- |
| **Class XII Toppers Verification** | Replace dummy topper names with verified CBSE marks | **COMPLETED** - Utsav Jain (97.6%), Darsh Sanoria (96.8%), Harshad Mahor (96.2%) added to `Results.jsx`. | Media team to provide high-res individual topper headshots for avatar cards. |
| **Session Year 2027-28** | Upgrade entire web footprint from 2026-27 to 2027-28 | **COMPLETED** - Updated across titles, meta tags, forms, notices, and copy. | Issue 2027-28 hardcopy fee circulars matching website figures. |
| **Campus Visit CTA** | Implement primary conversion visit booking flow | **COMPLETED** - Interactive modal + prefilled WhatsApp dispatch (`CampusVisitCTA.jsx`) to `+91 8860455000`. | Ensure Admissions desk WhatsApp number `8860455000` is monitored daily. |
| **Teaching Staff Disclosures** | Link verified faculty rosters without 404s | **COMPLETED** - `STAFF DETAILS PGT/TGT/PRT.pdf` verified in `documents/mandatory-disclosure/`. | Annual review of faculty list upon new academic appointments. |
| **Official Desk Messages** | Add welcome statements from Director, Principal & Assoc. Director | **COMPLETED** - Official messages published on `About.jsx`. | High-res studio portraits of all 3 leaders for website hero banners. |
| **Safety Committee Members** | Replace placeholder names in POCSO, Anti-Bullying committees | **COMPLETED** - Official members (Dr. Rashmi Singh Bajaj, Mr. Puneet, Ms. Rachna Anand) cited in disclosures. | Provide updated circular if committee composition changes. |
| **Virtual 360° Campus Tour** | "Start finding vendor" note from review | **PENDING SCHOOL MANAGEMENT** | Hire 360° Matterport / virtual tour agency to shoot interactive campus walkthrough. |
| **Linktree Scanner QR Code** | Place Linktree QR code on Contact Us page | **PENDING MARKETING TEAM** | Create official school Linktree URL and supply high-res QR code PNG graphic. |

---

## Official School Coordinates Reference

To prevent broken or conflicting data, all website components must reference these official, verified coordinates:

* **Official School Name:** Academic Heights World School (AHWS)
* **Affiliation:** Central Board of Secondary Education (CBSE Affiliation No. 2730105 | School Code: 25244)
* **Campus Address:** SD-QD Block, Pitampura, New Delhi, Delhi 110034, India
* **Primary Telephone:** `+91 8860455000`
* **WhatsApp Admissions Line:** `+91 8860455000` (Direct URL: `https://wa.me/918860455000`)
* **General Enquiries Email:** `info@ahws.edu.in`
* **Admissions Office Email:** `admissions@ahws.edu.in`
* **Campus Visiting Hours:** Monday - Saturday: 8:00 AM - 3:30 PM (Prior appointment recommended)
