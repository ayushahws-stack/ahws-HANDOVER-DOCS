# AHWS Website - Complete Site Map & Navigation Architecture

> **Architecture Status:** `100% IMPLEMENTED & RESOLVED`  
> **Last Updated:** December 19, 2026  
> **Target Environment:** WordPress / Elementor CMS & Official Domain (`https://ahws.edu.in/`)  
> **Current Session Compliance:** Academic Session 2027-28  
> **CBSE Affiliation No:** 2730105 | **School Code:** 85200  
> **Official Scripts & Integration Guide:** See `AHWS_OFFICIAL_WEBSITE_INTEGRATION_AND_SCRIPTS_GUIDE.md` (`/admission-criteria` primary admission route, `/admission#registration-form` official `ahwsedu-registation.php` embed, 360° Virtual Tour, Book Vendors List in Mandatory Disclosure, and 4 Google Forms).

---

## 1. Interactive Navigation Flowchart

```mermaid
graph TD
    classDef header fill:#1B2A4A,stroke:#D4AF37,stroke-width:2px,color:#fff,font-weight:bold;
    classDef page fill:#f8f9fa,stroke:#1B2A4A,stroke-width:1px,color:#333;
    classDef external fill:#edf2f7,stroke:#94a3b8,stroke-width:1px,stroke-dasharray: 5 5,color:#475569;
    classDef resolved fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff,font-weight:bold;

    Root((Home Page /)):::header

    %% Topbar & Portal Links
    subgraph Top Bar & Portals
    App[360 App Portal Login]:::external
    Careers[Careers & Job Openings /careers]:::page
    end
    Root -.-> App
    Root -.-> Careers

    %% Main Navigation Pillars
    NavAbout[ABOUT US]:::header
    NavAcademics[ACADEMICS]:::header
    NavWellbeing[WELL-BEING]:::header
    NavAdmissions[ADMISSION]:::header
    NavCampus[OUR CAMPUS]:::header
    NavContact[CONTACT US]:::header

    Root --> NavAbout
    Root --> NavAcademics
    Root --> NavWellbeing
    Root --> NavAdmissions
    Root --> NavCampus
    Root --> NavContact

    %% About Us Submenu
    NavAbout --> AboutOverview[Overview /about]:::page
    NavAbout --> AboutMD[Mandatory Disclosure /mandatory-disclosure]:::page
    NavAbout --> AboutAlumni[Alumni /alumni]:::page
    NavAbout --> AboutTC[TC Database /tc-database]:::resolved
    NavAbout --> AboutSafety[Safety & Committees /committees]:::page

    %% Academics Submenu
    NavAcademics --> AcadCurriculum[Curriculum /curriculum]:::page
    NavAcademics --> AcadBeyond[Beyond Curriculum /beyond-curriculum]:::page
    NavAcademics --> AcadLife[We Teach Life /we-teach-life]:::page
    NavAcademics --> AcadResults[Results & Achievements /results]:::resolved

    %% Well-Being Submenu
    NavWellbeing --> WBOverview[Well-Being Overview /well-being]:::page

    %% Admission Submenu (2027-28)
    NavAdmissions --> AdmInfo[Admission Process /admission]:::page
    NavAdmissions --> AdmFee[Fee Structure /fee-structure]:::page

    %% Our Campus Submenu
    NavCampus --> CampusGallery[Gallery /gallery]:::page
    NavCampus --> CampusInfra[Infrastructure /infrastructure]:::page
    NavCampus --> CampusBlog[School Blogs /blog]:::page
    NavCampus --> CampusEvents[News & Events /events]:::page
    NavCampus --> CampusNotice[Notice Board /notice-board]:::page

    %% Contact Us & Footer
    NavContact --> ContactPage[Contact Us /contact]:::page
    Root -.-> FAQPage[Dedicated FAQ Page /faqs]:::resolved
    Root -.-> PrivacyPage[Privacy Policy /privacy-policy]:::resolved
    Root -.-> TermsPage[Terms & Conditions /terms-and-conditions]:::resolved
    Root -.-> TrustStrip[Homepage Trust Strip]:::resolved
    Root -.-> Testimonials[7 YouTube Shorts Testimonials]:::resolved
    Root -.-> CampusVisit[Campus Visit Modal & WhatsApp]:::resolved
```

---

## 2. Complete Hierarchical Site Map (List View)

### Top Bar & Quick Portals
* **360° App Login:** `https://ah5000.skeducations.com/` *(External Parent/Student ERP Portal)*
* **Careers / Jobs:** `/careers` *(Online faculty & staff recruitment form)*

### 1. Home (`/`)
* **Hero Section:** Video player + Instant Admission Enquiry Form (2027-28).
* **Trust Strip:** 6 Stat Highlights (CBSE Affiliation #2730105, 150+ CCTV Cameras, 6,000+ Library Books, 9 Sports Offered, 100% Pass Rate, 50+ Awards Won).
* **Campus Visit CTA:** Interactive Modal Booking Flow redirecting to official WhatsApp (`+91 8860455000`).
* **World-Class Facilities:** Bento grid with 3D preview cards (`/#facilities`).
* **Why Join AHWS?:** 6 Core Educational Pillars (`/#why-join`).
* **Uniqueness Defined:** Experiential pedagogy (`/#uniqueness`).
* **A Day at AHWS:** Routine, schedule, and student experience (`/#day-at-ahws`).
* **Parents' Voice Video Testimonials:** 7 official parent YouTube Shorts videos (IDs: `l4U246_1EXg`, `bE4JHoZbJl0`, `Cl6OWcZ0phc`, `vCmW2C53S8s`, `mqET9cpzXFo`, `RZt2xw9BJW0`, `38Sh-4oAPl8`) in a 3+3+1 centered grid with 9:16 vertical video player modal and `img.youtube.com` poster thumbnails.
* **Campus Photo Gallery Preview:** High-resolution campus highlights (`/#gallery-preview`).

### 2. About Us (`/about`)
* **Vision & Leadership:** Director Rosy Ahuja & Principal Rachna Anand messages (`/about#leadership`).
* **Our Journey:** Educational legacy from Bachpan to AHWS (`/about#journey`).
* **Why Choose AHWS:** Strategic Differentiators (`/about#why-ahws`).
* **360° Mobile App:** Integrated parent-teacher communication system (`/about#app`).
* **Student Counselling:** Emotional and psychological support ecosystem (`/about#counselling`).
* **Mandatory Disclosure:** Official CBSE Appendix IX documentation (`/mandatory-disclosure`).
* **Transfer Certificate (TC) Database:** Live student certificate verification engine (`/tc-database`).
* **Safety & School Committees:** POCSO, Anti-Bullying, Grievance, and Safety bodies (`/committees`).
* **Alumni Network:** Past student achievements and alumni community (`/alumni`).

### 3. Academics (`/curriculum` / `/academics`)
* **SPROUT Curriculum:** Playgroup through Senior Secondary educational stages (`/curriculum#sprout-curriculum`).
* **Academic Stages:** Foundational, Preparatory, Middle, and Secondary stages (`/curriculum#academic-stages`).
* **Learning & Pedagogy:** Experiential and inquiry-driven methods (`/curriculum#pedagogy`).
* **Examinations & Evaluation:** Continuous comprehensive assessment schedules (`/curriculum#examination`).
* **Textbooks & Syllabus:** Prescribed CBSE & NCERT books with syllabus download (`/curriculum#textbooks`).
* **Beyond Curriculum:** Wordsworth Language Lab, STEM, Decode Startup (`/beyond-curriculum`).
* **We Teach Life:** Core human values, life skills, community gratitude (`/we-teach-life`).
* **Results & Achievements:** Verified Class X & XII CBSE Board Toppers (`/results`).

### 4. Well-Being (`/well-being`)
* **Well-Being Overview:** Holistic emotional, mental, and physical wellness framework (`/well-being#overview`).
* **Mentor-Mentee System:** 1-on-1 educator mentorship program (`/well-being#mentor-mentee`).
* **Life Skills Development:** Conflict resolution, mindfulness, resilience (`/well-being#life-skills`).
* **Professional Counselling Team:** Dr. Rashmi Bajaj Singh & in-house counselors (`/well-being#counselling-team`).

### 5. Admission (`/admission`) - *Academic Session 2027-28*
* **Admission Journey & Enquiry:** Online registration form for Session 2027-28 (`/admission#admission-journey`).
* **Age Eligibility Criteria:** Verified age norms for Pre-Nursery to Class XII (`/admission#age-criteria`).
* **6-Step Admission Process:** Registration, assessment, interaction, document verification, fee payment, welcome kit (`/admission#admission-process`).
* **Transport & Bus Routes:** GPS-enabled fleets and security escort protocols (`/admission#transport`).
* **Required Documentation:** Checklist for birth certificate, TC, address proof, photos (`/admission#documents`).
* **Admission FAQ Accordion:** Quick resolution for common admission inquiries (`/admission#faq`).
* **Fee Structure:** Full transparent fee breakdown for Session 2027-28 (`/fee-structure`).

### 6. Our Campus (`/gallery`)
* **Campus Photo Gallery:** Category-filtered photo albums (`/gallery#photos`).
* **Video Gallery:** Tour videos and event coverage (`/gallery#videos`).
* **Student Achievers:** Academic and sports honors showcase (`/gallery#achievers`).
* **Infrastructure:** Smart classrooms, robotics lab, libraries, sports grounds (`/infrastructure`).
* **School Blogs:** Articles, educational perspectives, campus stories (`/blog`).
* **News & Events:** Awards, accolades, inter-school achievements (`/events`).
* **Notice Board:** Official school circulars and exam schedules (`/notice-board`).

### 7. Legal, Support & Connect
* **Contact Us:** School campus address, phone numbers, map, contact form (`/contact`).
* **Dedicated FAQ Page:** Comprehensive categorized questions & answers (`/faqs`).
* **Careers at AHWS:** Teacher and administrative job application portal (`/careers`).
* **Privacy Policy:** Student record handling, cookies, and grievance details (`/privacy-policy`).
* **Terms & Conditions:** Institutional admission rules, fee guidelines, and jurisdiction (`/terms-and-conditions`).

---

## 3. Route & Implementation Matrix (24 Active Production Routes)

| # | Route Path | React Component | Primary Function | Session 2027-28 Status | Implementation Status |
|:---:|:---|:---|:---|:---:|:---:|
| 1 | `/` | `Home.jsx` | School homepage, hero, trust strip, 7 Shorts, campus visit CTA | `COMPLIANT` | `ACTIVE` |
| 2 | `/about` | `About.jsx` | Mission, history, leadership, and 360 app integration | `COMPLIANT` | `ACTIVE` |
| 3 | `/admission` | `Admission.jsx` | 6-step admissions guide, enquiry form, age criteria | `COMPLIANT` | `ACTIVE` |
| 4 | `/fee-structure` | `FeeStructure.jsx` | Official fee schedule, quarterly slabs, payment rules | `COMPLIANT` | `ACTIVE` |
| 5 | `/tc-database` | `TCDatabase.jsx` | Real-time student transfer certificate lookup & verification | `COMPLIANT` | `ACTIVE` |
| 6 | `/curriculum` | `Curriculum.jsx` | Academic framework, stages, syllabus & planner downloads | `COMPLIANT` | `ACTIVE` |
| 7 | `/academics` | `Curriculum.jsx` | Direct alias/redirect to curriculum | `COMPLIANT` | `ACTIVE` |
| 8 | `/beyond-curriculum` | `BeyondCurriculum.jsx` | Wordsworth lab, sports academy, Decode Startup | `COMPLIANT` | `ACTIVE` |
| 9 | `/we-teach-life` | `WeTeachLife.jsx` | Character building, gratitude, value-based education | `COMPLIANT` | `ACTIVE` |
| 10 | `/results` | `Results.jsx` | CBSE Class X & XII toppers, pass rates, 3-year gazette | `COMPLIANT` | `ACTIVE` |
| 11 | `/well-being` | `Wellbeing.jsx` | Student wellness, counseling team, mentor-mentee system | `COMPLIANT` | `ACTIVE` |
| 12 | `/faqs` | `FAQPage.jsx` | Dedicated accordion FAQ page covering admissions, fees, safety | `COMPLIANT` | `ACTIVE` |
| 13 | `/infrastructure` | `Infrastructure.jsx` | Smart labs, library, grounds, transport fleet, CCTV | `COMPLIANT` | `ACTIVE` |
| 14 | `/facilities` | `Infrastructure.jsx` | Alias route for campus infrastructure | `COMPLIANT` | `ACTIVE` |
| 15 | `/gallery` | `Gallery.jsx` | Photo albums, video highlights, campus life gallery | `COMPLIANT` | `ACTIVE` |
| 16 | `/campus` | Redirect (`/gallery`) | Auto-redirects legacy links to gallery | `COMPLIANT` | `ACTIVE` |
| 17 | `/blog` | `Blog.jsx` | Long-form educational articles with reader modal | `COMPLIANT` | `ACTIVE` |
| 18 | `/events` | `Events.jsx` | School events calendar, awards, celebrations | `COMPLIANT` | `ACTIVE` |
| 19 | `/notice-board` | `NoticeBoard.jsx` | Live administrative circulars, vacation notices, planners | `COMPLIANT` | `ACTIVE` |
| 20 | `/mandatory-disclosure` | `MandatoryDisclosure.jsx` | CBSE Appendix IX mandatory public disclosures & 30 PDFs | `COMPLIANT` | `ACTIVE` |
| 21 | `/committees` | `Committees.jsx` | POCSO, PTA, SMC, Internal Complaints Committee | `COMPLIANT` | `ACTIVE` |
| 22 | `/careers` | `Careers.jsx` | Faculty recruitment openings & CV upload form | `COMPLIANT` | `ACTIVE` |
| 23 | `/privacy-policy` | `PrivacyPolicy.jsx` | Legal privacy disclosures, student data handling | `COMPLIANT` | `ACTIVE` |
| 24 | `/terms-and-conditions` | `TermsAndConditions.jsx`| Legal terms of admission, code of conduct, fees | `COMPLIANT` | `ACTIVE` |
| 25 | `/contact` | `ContactUs.jsx` | Google Maps embed, phone lines, contact inquiry form | `COMPLIANT` | `ACTIVE` |
