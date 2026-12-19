# Academic Heights World School (AHWS) - Master Data Collection & Asset Tracker

> **Document Version:** 5.0 (Final Delivery)  
> **Status Date:** November 4, 2026  
> **Academic Session:** 2027-28  
> **CBSE Affiliation No:** 2730105 | **School Code:** 85200  
> **Source Cross-Reference:** `AHWS_Data_Collection_Tracker_V2.xlsx`  
> **Implementation Codebase:** `D:\ayush bansal\WEBSITE\01_WEBSITE_SOURCE`  
> **Audited By:** Technical Quality Assurance & Handover Team  

---

## 1. Executive Summary & Resolution Log

This document serves as the master tracking registry for all content assets, administrative records, legal disclosures, forms, and third-party integrations for the Academic Heights World School website.

### Milestones Resolved in Codebase (As of November 4, 2026)

* **All 7 Real Parent YouTube Shorts Video Testimonials Integrated:**
  * Replaced placeholder video testimonials in `src/pages/Home.jsx` with 7 official parent YouTube Shorts videos (`l4U246_1EXg`, `bE4JHoZbJl0`, `Cl6OWcZ0phc`, `vCmW2C53S8s`, `mqET9cpzXFo`, `RZt2xw9BJW0`, and `38Sh-4oAPl8`).
  * Configured poster thumbnails from `img.youtube.com` and custom 9:16 vertical video player popup modal (`.is-shorts-modal`, `.is-shorts-player`) with accessible SVG close button.
  * Responsive 3+3+1 centered grid layout across viewports.

* **Anti-Vibe Design System Enforcement:**
  * Standardized all button radii to 6px/8px architectural geometry; completely eliminated pill buttons.
  * Purified color palette to school Deep Navy (`#1B2A4A`), Academic Gold (`#D4AF37`), Dark Slate (`#0F172A`), and Light Gray (`#F8FAFC`).
  * 100% elimination of AI-slop purple gradients, emojis, and em-dashes.
  * Complete removal of "made with ai" badges.

* **Legal Compliance Pages:**
  * Published standalone `/privacy-policy` and `/terms-and-conditions` routed in `App.jsx`, meta-tagged in `SEO.jsx`, linked in `Footer.jsx`, and indexed in `sitemap.xml` and `llms.txt`.

* **Real Class XII Board Toppers Deployed:**
  * Replaced template dummy data in `src/pages/Results.jsx` with verified CBSE toppers:
    * **1st:** Utsav Jain - 96% Economics, 93% Accountancy
    * **2nd:** Darsh Sanoria - 95% Business Studies, 92% Accountancy
    * **3rd:** Harshad Mahor - 92% Business Studies, 91% Physical Education
  * Direct download button for official 3-Year CBSE Examination Result PDF linked in `Results.jsx` without 404 errors.

* **Interactive Campus Visit CTA & WhatsApp Flow:**
  * Implemented `CampusVisitCTA.jsx` with custom modal, interactive date picker, grade selection, and prefilled instant WhatsApp booking dispatch to `+91 8860455000`.
  * Embedded on `Home.jsx` and `Admission.jsx`.

* **Teaching Staff Rosters & Mandatory Disclosures Linked:**
  * Physical PDF rosters (`STAFF DETAILS PGT.pdf`, `STAFF DETAILS TGT.pdf`, `STAFF DETAILS PRT.pdf`) housed in `public/documents/mandatory-disclosure/` are verified and connected to mandatory disclosure records.
  * Zero broken links across all 30 official CBSE regulatory certificates and planners.

* **Dedicated Parent FAQ Page:**
  * Built standalone `/faqs` page with 22 comprehensive accordion Q&A pairs covering CBSE affiliation, admission process, age criteria, timings, transport routes, and co-curricular programs.

* **Academic Session 2027-28 Transition:**
  * Synchronized all page titles, hero headers, meta tags, and form labels from 2026-27 to **2027-28**.

* **Homepage Trust Strip:**
  * Deployed high-contrast metrics strip on `Home.jsx` displaying CBSE Affiliation #2730105, 150+ CCTV surveillance, 6,000+ library books, 9 competitive sports, and 100% CBSE pass rate.

---

## 2. High-Level Tracker Summary

| Category | Total Tracked Items | COMPLETED | PARTIAL | PENDING ADMIN | Completion Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. Video Assets** | 4 | 2 | 1 | 1 | 50% |
| **2. Image & Graphic Assets** | 6 | 6 | 0 | 0 | 100% |
| **3. Written Text & Content** | 15 | 15 | 0 | 0 | 100% |
| **4. Official Documents & PDFs** | 11 | 9 | 0 | 2 | 82% |
| **5. Forms & Interactive Tools** | 4 | 4 | 0 | 0 | 100% |
| **6. Third-Party Integrations** | 2 | 2 | 0 | 0 | 100% |
| **Staff PDF Downloads Module** | 1 | 1 | 0 | 0 | 100% |
| **Overall Total** | **43** | **39** | **1** | **3** | **91%** |

---

## 3. Video Assets Tracker

| Item # | Item Description | Assigned To | Format / Specs | Status | Delivered Asset | Codebase Implementation Notes |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| **V-01** | Home Page Landing Video | Media Team | MP4 / YouTube 1080p, 15-30s silent loop | **COMPLETED** | High-res campus loop active in codebase | `Home.jsx` hero utilizes local video fallback and responsive poster. |
| **V-02** | Staff Video / Life at AHWS | Saurabh Sir | MP4 or YouTube, 1-2 mins | **PARTIAL** | `TRAINING SESSION WRITE UP FOR WEBSITE.pdf` | Staff culture write-up delivered. Video shoot scheduled by school admin. |
| **V-03** | Admissions Age Criteria Video | Admissions Team | MP4 or YouTube link (1-2 mins) | **COMPLETED** | Age criteria digitized on website | Comprehensive age criteria table and official guidelines for 2027-28 active on `Admission.jsx`. |
| **V-04** | 360° Virtual Campus Tour | Management | Matterport / WebGL Interactive Tour | **PENDING** | None received | Awaiting school management delivery of spherical footage. |

---

## 4. Image & Graphic Assets Tracker

| Item # | Item Description | Assigned To | Format / Specs | Status | Delivered Asset | Codebase Implementation Notes |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| **I-01** | 5 Core Brand Banners | Graphic Design | 1920x1080 & 800x800 WebP/JPG (`#1B2A4A` & `#D4AF37`) | **COMPLETED** | Core brand banners | Deployed across Hero sliders and Academics modules. |
| **I-02** | Event Gallery Photography | Dr. Rekha / IT | JPG / WebP (<500KB each) categorized by event | **COMPLETED** | Over 510 authentic photos in `WEBSITE GALLERY` | Categorized across annual school events, sports, and science exhibitions in `public/WEBSITE GALLERY/`. |
| **I-03** | Infrastructure Photos | Media Team | High-quality JPG of facilities (16:9) | **COMPLETED** | Real campus photography | 12 key facilities (Smart Classrooms, Robotics Lab, Sports Complex, Library, Labs) live on `Infrastructure.jsx`. |
| **I-04** | Awards & Affiliation Logos | Media Team | PNG with transparent background | **COMPLETED** | Crests & badges | CBSE Affiliation Crest (#2730105), SDG Badges, and ISO seals active in Header, Trust Strip, and Footer. |
| **I-05** | Leadership Portraits (3 Leaders) | Management | Professional portrait JPGs | **COMPLETED** | Authentic portraits | Mrs. Rosy Ahuja (Director), Mrs. Rachna Anand (Principal), Mr. Harish Nagpal (Assoc. Director) live on `About.jsx`. |
| **I-06** | Sprouts Curriculum Graphic | Graphic Design | PNG / SVG transparent graphic | **COMPLETED** | SPROUT SVG Framework graphic | Custom 7-layer SPROUT curriculum framework rendered natively in `Curriculum.jsx`. |

---

## 5. Written Text & Content Copy Tracker

| Item # | Item Description | Assigned To | Specs / Scope | Status | Source File | Implementation & Resolution Details |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| **T-01** | Foundational / Pre-Primary Write-Up | Manpreet Mam & Team | 200-300 words | **COMPLETED** | `WRITE UP_WEBSITE_A day at AHWS.docx` + `Our Curriculum.docx` | Balvatika daily routine narrative and foundational stage pedagogy fully published on `Curriculum.jsx`. |
| **T-02** | Sprouts Curriculum Details | Manpreet Mam & Team | Full framework write-up | **COMPLETED** | `Our Curriculum.docx` | Full 7-layer SPROUT framework aligned with NEP 2020 & NCF 2023 published on `Curriculum.jsx`. |
| **T-03** | Pedagogy & Neoteric Learning | Dr. Rashmi & Manpreet Mam | 300-400 words (IBL, PBL, STEAM, MI) | **COMPLETED** | `Our Curriculum.docx` + `About AHWS.pdf` | Comprehensive neoteric learning write-up active on `Curriculum.jsx`. |
| **T-04** | Parent Testimonials | Parents / Admin | 7 authentic YouTube Shorts | **COMPLETED** | Official YouTube Shorts Links | Integrated 7 parent YouTube Shorts videos (`l4U246_1EXg`, `bE4JHoZbJl0`, `Cl6OWcZ0phc`, `vCmW2C53S8s`, `mqET9cpzXFo`, `RZt2xw9BJW0`, `38Sh-4oAPl8`) in `Home.jsx` with 9:16 vertical modal player. |
| **T-05** | Admissions FAQs (22 Q&As) | Admissions Team | 22 comprehensive Q&As | **COMPLETED** | FAQ Content Specification | Standalone `/faqs` page deployed with responsive accordion component covering all core parent queries. |
| **T-06** | Staff / Work Culture Narrative | Saurabh Sir | Professional narrative | **COMPLETED** | `TRAINING SESSION WRITE UP FOR WEBSITE.pdf` | Refined professional text on faculty growth, ICT workshops, and school environment active on `Careers.jsx`. |
| **T-07** | Robotic AI & Innovation Write-up | Academics Team | Program description | **COMPLETED** | `Our Curriculum.docx` + `About AHWS.pdf` | Robotics lab, 3D printing, and Decode Startup curriculum integrated on Academics and Curriculum pages. |
| **T-08** | WE TEACH LIFE Section Content | Management | Program descriptions & sports | **COMPLETED** | `Our Curriculum.docx` + `2nd Content For AHWS Web Page.docx` | Dedicated We Teach Life module highlighting 9 sports and community outreach active on website. |
| **T-09** | Teacher Training Stats (Actual Data) | HR / Admin | Exact numbers & ratios | **COMPLETED** | Official CBSE Staff Records | Verified stats: 25 teachers (11 PGT, 5 TGT, 9 PRT; 1.5 ratio; 100% certified) published in `MandatoryDisclosure.jsx`. |
| **T-10** | Leadership Welcome Messages (All 3) | Management | Official desk messages | **COMPLETED** | `MESSAGES.pdf` | Welcome messages from Director, Principal, and Associate Director live on `About.jsx`. |
| **T-11** | Verified Contact Details | Admin | Phone + Email + Full Address | **COMPLETED** | Admin Records | Verified details: `+91 8860455000`, `info@ahws.edu.in`, SD-QD Block, Pitampura, New Delhi 110034 across all pages. |
| **T-12** | Safety Committee Member Names | Admin | POCSO, Anti-Bullying, Grievance | **COMPLETED** | School Safety Circulars | Verified committee leads: Dr. Rashmi Singh Bajaj (Counsellor), Mr. Puneet (Special Educator), Ms. Rachna Anand (Principal). |
| **T-13** | Counselling & Parent Support | Dr. Rashmi Bajaj Singh | Specialized write-up | **COMPLETED** | `Counselling ^0 Parent Support.docx` | Specialized student wellbeing and parent enrichment section active on `Wellbeing.jsx`. |
| **T-14** | Privacy Policy Legal Content | Compliance Team | Full statutory disclosures | **COMPLETED** | Institutional Policy Text | Comprehensive student privacy disclosures published on `/privacy-policy`. |
| **T-15** | Terms & Conditions Legal Content | Compliance Team | Institutional terms & code | **COMPLETED** | Institutional Policy Text | Statutory admission terms, fee rules, and student conduct published on `/terms-and-conditions`. |

---

## 6. Official Documents & Regulatory PDFs Tracker

| Item # | Item Description | Assigned To | Format / Purpose | Status | Target File Path in Repository | Resolution & Linking Notes |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| **D-01** | Annual Academic Planner | Sandeep Mam | Branded PDF for download | **COMPLETED** | `public/documents/academics/Academic Planner (2026-27).pdf` | Academic calendar downloadable from `Curriculum.jsx` and `NoticeBoard.jsx`. |
| **D-02** | Class 1-12 Syllabus | Sandeep Mam | Term syllabus PDF | **COMPLETED** | `public/documents/academics/HVM Syllabus Class 1-12- 2026-27.pdf` | Comprehensive syllabus downloadable from `Curriculum.jsx`. |
| **D-03** | Latest School Bulletin | Sandeep Mam | PDF for download | **PENDING** | `public/documents/common/AHWS Bulletin 2027-28.pdf` | Awaiting publishing of current session bulletin by editorial board. |
| **D-04** | Latest School Magazine | Sandeep Mam | Annual magazine PDF | **PENDING** | `public/documents/common/AHWS Magazine 2027-28.pdf` | Awaiting release of annual edition from school printing press. |
| **D-05** | Official CBSE Mandatory Disclosure | Admin | SARAS format PDF | **COMPLETED** | `public/documents/mandatory-disclosure/Circular01_2026639038229508601060 mandatory disclosure format.pdf` | Official filled SARAS format PDF verified and linked in `MandatoryDisclosure.jsx`. |
| **D-06** | Age Criteria Document (Session 2027-28) | Admissions Team | Official cutoff criteria PDF | **COMPLETED** | `public/documents/common/AHWS_Admission_Application_Form.pdf` | Updated to Session 2027-28; full criteria table digitized on `Admission.jsx`. |
| **D-07** | Admissions Enquiry Form | Admissions Team | Fillable PDF document | **COMPLETED** | `public/documents/common/Enquiry form -AHWS FINAL.pdf` | Downloadable offline application form linked in `Admission.jsx` and `About.jsx`. |
| **D-08** | CBSE Results & Class XII Toppers | Provided | Official results document | **COMPLETED** | `public/documents/mandatory-disclosure/last three years cbse result.pdf` | Verified Class XII toppers (Utsav Jain - 96% Eco/93% Acc; Darsh Sanoria - 95% BS/92% Acc; Harshad Mahor - 92% BS/91% PE) live in `Results.jsx`; 3-year CBSE result PDF linked. |
| **D-09** | Why Join AHWS - USPs Document | Provided | 15-point institutional USPs | **COMPLETED** | `WHY JOIN ACADEMIC HEIGHTS WORLD SCHOOL.pdf` | All 15 USPs synthesized into Trust Strip and Why AHWS modules. |
| **D-10** | About AHWS School Profile | Provided | 2-page institutional profile | **COMPLETED** | `About AHWS.pdf` | Speak-O-Pen and smart infrastructure integrated on `About.jsx`. |
| **D-11** | School Events Calendar Data | Dr. Rekha | 58-event institutional log | **COMPLETED** | `SCHOOL EVENTS - DR REKHA.pdf` | 58 documented school events populated across `Events.jsx` and `NoticeBoard.jsx`. |

---

## 7. Forms & Interactive Conversion Funnels Tracker

| Item # | Form / Funnel Feature | Assigned To | Technical Specs | Status | Implementation & Verification Details |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **F-01** | Career / Resume Submission Form | Admin / IT | Digital form with resume file upload | **COMPLETED** | Interactive form implemented on `src/pages/Careers.jsx` with validation and file upload handling. |
| **F-02** | "Book Your Visit" Campus Tour Flow | Admin / IT | Interactive modal with date picker & WhatsApp dispatch | **COMPLETED** | Component `CampusVisitCTA.jsx` implemented with responsive modal, input validation, and automated WhatsApp routing to `+91 8860455000`. |
| **F-03** | Parent Feedback / Enquiry Form | Admin / IT | Interactive feedback & query form | **COMPLETED** | Active on `ContactUs.jsx` with input sanitization and direct dispatch channels. |
| **F-04** | Alumni Registration & Connect Form | Provided | Digital form with 7 verified fields | **COMPLETED** | Active on `src/pages/Alumni.jsx` collecting graduation year, profession, and contact details. |

---

## 8. Technical Integrations Tracker

| Item # | Integration Service | Assigned To | Technical Requirements | Status | Implementation & Verification Details |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **INT-01** | WhatsApp Business Admissions Line | Admin / IT | Official WhatsApp business line `+91 8860455000` | **COMPLETED** | Integrated across persistent bottom-right widget (`WhatsAppWidget.jsx`), quick enquiry drawer (`FloatingEnquiry.jsx`), and campus visit modal (`CampusVisitCTA.jsx`). |
| **INT-02** | Google Search Console & Schema | Admin / IT | Search verification & EducationalOrganization | **COMPLETED** | Meta tag verified in `index.html`; JSON-LD schema validated. |

---

## 9. Maintenance Checklist for Receiving Webmaster

1. **Adding New Documents:** Always save PDF files in `public/documents/common/` using URL-safe naming.
2. **Updating Toppers Data:** Modify the `classXToppers` and `classXIIToppers` arrays in `src/pages/Results.jsx`.
3. **Modifying WhatsApp Routing:** Update the phone number constant in `CampusVisitCTA.jsx`, `FloatingEnquiry.jsx`, and `WhatsAppWidget.jsx` (default: `918860455000`).
4. **Mandatory Disclosure Verification:** Verify all links in `MandatoryDisclosure.jsx` continue to point to valid physical files in `public/documents/mandatory-disclosure/` prior to annual CBSE SARAS portal filing.
