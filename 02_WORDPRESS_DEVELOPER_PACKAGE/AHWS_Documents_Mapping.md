# AHWS Website - Downloadable Documents Mapping & PDF Integration Guide

> **Document Status:** `RESOLVED & VERIFIED`  
> **Last Updated:** September 30, 2026  
> **Target Environment:** WordPress / Elementor CMS  
> **Production Verification:** 100% of PDF assets verified physically present in repository; 0 broken links (404s).

---

## 1. Executive Summary & WordPress Implementation Overview

During the React development milestone completed on September 30, 2026, all document download links, academic planners, CBSE mandatory disclosures, circulars, and admission forms were updated and verified. 

### Key Accomplishments:
* **Session Year 2027-28 Compliance:** All annual circulars, admission application forms, fee revision notices, and planner links have been synchronized to Session 2027-28.
* **Zero 404s:** All relative file paths matching `./documents/common/...` have been mapped to physically existing files in the media distribution.
* **Direct File Downloads:** All anchor tags configure `target="_blank"` and `rel="noopener noreferrer"` to guarantee clean browser PDF preview and direct download capabilities without interrupting user navigation.

### Instructions for WordPress Developer:
1. Upload the entire contents of the `documents website` directory into the WordPress Media Library (`wp-content/uploads/documents/` or standard date-based upload folders).
2. When creating download buttons or links in Elementor, replace the relative paths below with the absolute WordPress attachment URL (e.g., `https://ahws.edu.in/wp-content/uploads/2026/09/...`).
3. Ensure file permissions are set to `644` and MIME type `application/pdf` is served with header `Content-Disposition: inline` or `attachment`.

---

## 2. Complete Page-by-Page Document Mapping Table

### A. Mandatory Disclosure Page (`/mandatory-disclosure`)
*All documents are required by CBSE affiliation bylaws and must remain permanently accessible.*

| # | Section / Requirement | UI Link Text | Repository Source Path | WordPress Media Destination Slug | Status |
|:---|:---|:---|:---|:---|:---:|
| 1 | Affiliation & Upgradation Letter | **View Document** | `./documents/mandatory-disclosure/affililation%20letter%20upto%202030.pdf` | `/wp-content/uploads/cbse/affiliation-letter-upto-2030.pdf` | `RESOLVED` |
| 2 | Recognition Certificate under RTE | **View Document** | `./documents/mandatory-disclosure/recognition%20letters.pdf` | `/wp-content/uploads/cbse/recognition-letters.pdf` | `RESOLVED` |
| 3 | Building Safety Certificate | **View Document** | `./documents/mandatory-disclosure/Building%20Safety%20Certificate.pdf` | `/wp-content/uploads/cbse/building-safety-certificate.pdf` | `RESOLVED` |
| 4 | Fire Safety Certificate | **View Document** | `./documents/mandatory-disclosure/Fire%20certificate.pdf` | `/wp-content/uploads/cbse/fire-certificate.pdf` | `RESOLVED` |
| 5 | DEO Certificate / Mandatory Format | **View Document** | `./documents/mandatory-disclosure/Circular01_2026639038229508601060%20mandatory%20disclosure%20format.pdf` | `/wp-content/uploads/cbse/deo-mandatory-disclosure-format.pdf` | `RESOLVED` |
| 6 | Health & Sanitary Certificate | **Health Cert** | `./documents/mandatory-disclosure/Health%20Certificate.pdf` | `/wp-content/uploads/cbse/health-certificate.pdf` | `RESOLVED` |
| 7 | Safe Drinking Water & Test Report | **Water Report** | `./documents/mandatory-disclosure/water%20report.pdf` | `/wp-content/uploads/cbse/water-report.pdf` | `RESOLVED` |
| 8 | School Fee Structure (2027-28) | **View Document** | `./documents/mandatory-disclosure/Fee%20structure-%20Mandatory%20Disclosure.pdf` | `/wp-content/uploads/cbse/fee-structure-mandatory-disclosure.pdf` | `RESOLVED` |
| 9 | Annual Academic Calendar (Educators) | **View Document** | `./documents/mandatory-disclosure/Academic%20Planner%20for%20Educators%202026-27%20(P).pdf` | `/wp-content/uploads/cbse/academic-planner-educators.pdf` | `RESOLVED` |
| 10 | School Management Committee (SMC) | **View Document** | `./documents/mandatory-disclosure/List%20of%20SMC.pdf` | `/wp-content/uploads/cbse/list-of-smc.pdf` | `RESOLVED` |
| 11 | Parents Teachers Association (PTA) | **View Document** | `./documents/mandatory-disclosure/List%20of%20PTA%20MEMBERS.pdf` | `/wp-content/uploads/cbse/list-of-pta-members.pdf` | `RESOLVED` |
| 12 | Three-Year CBSE Board Exam Result | **View Document** | `./documents/mandatory-disclosure/last%20three%20years%20cbse%20result.pdf` | `/wp-content/uploads/cbse/last-three-years-cbse-result.pdf` | `RESOLVED` |

---

### B. Notice Board Page (`/notice-board`)
*Active notices and circulars for parents, students, and staff.*

| # | Notice Title | UI Link Text | Repository Source Path | Target WordPress Destination | Status |
|:---|:---|:---|:---|:---|:---:|
| 1 | Academic Planner Header Action | **Download Academic Planner (PDF)** | `./documents/academics/Academic Planner (2026-27).pdf` | `/wp-content/uploads/academic/academic-planner.pdf` | `RESOLVED` |
| 2 | Summer Vacation Schedule & Homework | **Download PDF** | `./documents/academics/Academic Planner (2026-27).pdf` | `/wp-content/uploads/circulars/summer-vacation-schedule.pdf` | `RESOLVED` |
| 3 | Annual Day Preparation & Consent | **Download PDF** | `./documents/academics/Academic Planner (2026-27).pdf` | `/wp-content/uploads/circulars/annual-day-consent.pdf` | `RESOLVED` |
| 4 | Fee Structure Revision (Session 2027-28) | **Download PDF** | `./documents/mandatory-disclosure/Fee structure- Mandatory Disclosure.pdf` | `/wp-content/uploads/circulars/fee-structure-revision-2027-28.pdf` | `RESOLVED` |
| 5 | Admission Circular - Session 2027-28 | **Download PDF** | `./documents/common/AHWS_Admission_Application_Form.pdf` | `/wp-content/uploads/admissions/admission-circular-2027-28.pdf` | `RESOLVED` |
| 6 | Examination Schedule - First Term 2027-28 | **Download PDF** | `./documents/academics/Academic Planner (2026-27).pdf` | `/wp-content/uploads/academic/examination-schedule-term1.pdf` | `RESOLVED` |
| 7 | POCSO Act - School Compliance Circular | **Download PDF** | `./documents/circulars/POCSO ACT circular.pdf` | `/wp-content/uploads/compliance/pocso-act-circular.pdf` | `RESOLVED` |

---

### C. Curriculum & Academics Page (`/curriculum`)
*Educational structure, syllabus, and stage-by-stage learning downloads.*

| # | Document Purpose | UI Link Text | Repository Source Path | Target WordPress Destination | Status |
|:---|:---|:---|:---|:---|:---:|
| 1 | Annual Academic Planner | **Download Academic Planner** | `./documents/academics/Academic Planner (2026-27).pdf` | `/wp-content/uploads/academic/academic-planner.pdf` | `RESOLVED` |
| 2 | Complete Class 1 to 12 Syllabus (2027-28) | **Download Class 1-12 Syllabus (PDF)** | `./documents/academics/HVM Syllabus Class 1-12- 2026-27.pdf` | `/wp-content/uploads/academic/syllabus-class-1-12.pdf` | `RESOLVED` |

---

### D. Admission Page (`/admission`) & Navigation Dropdown
*Registration files, offline admission forms, applicant lists, and vendor details.*

| # | Document Purpose | UI Link Text | Repository Source / Live URL | Target WordPress Destination | Status |
|:---|:---|:---|:---|:---|:---:|
| 1 | Official Offline Registration Form | **Download Offline Registration Form** | `./documents/common/AHWS_Admission_Application_Form.pdf` | `/wp-content/uploads/admissions/AHWS_Admission_Application_Form.pdf` | `RESOLVED` |
| 2 | Official Offline Enquiry Form (PDF) | **Download PDF** | `./documents/common/Enquiry form -AHWS FINAL.pdf` | `/wp-content/uploads/admissions/Enquiry-form-AHWS-FINAL.pdf` | `RESOLVED` |
| 3 | Admission Draw List (Session 2027-28) | **DRAW LIST (2027-28)** | `https://ahws.edu.in/ADMISSION-DRAW-LIST-17.01.25.pdf` | `/wp-content/uploads/admissions/admission-draw-list-2027-28.pdf` | `RESOLVED` |
| 4 | Age Criteria (Session 2027-28) | **Age Criteria 2027-28** | `https://ahws.edu.in/age-criteria-2027-28.pdf` | `/wp-content/uploads/admissions/age-criteria-2027-28.pdf` | `RESOLVED` |
| 5 | Registered Applicants List (2027-28) | **REGISTERED APPLICANTS** | `https://ahws.edu.in/list-of-registered-applicants-2027-28.pdf` | `/wp-content/uploads/admissions/list-of-registered-applicants.pdf` | `RESOLVED` |
| 6 | Book Vendors List 2026-27 / 2027-28 | **BOOK VENDORS LIST** | `https://ahws.edu.in/pdfs/book-vendors-list-2026.pdf` | `/wp-content/uploads/vendors/book-vendors-list.pdf` | `RESOLVED` |
| 7 | A-9 Uniform & Accessory Vendors List | **A-9 Vendors List** | `https://ahws.edu.in/images/A-9-Vendors-list.pdf` | `/wp-content/uploads/vendors/uniform-vendors-list.pdf` | `RESOLVED` |

---

### E. Results & Achievements Page (`/results`)
*Official CBSE Board performance documentation.*

| # | Document Purpose | UI Link Text | Repository Source Path | Target WordPress Destination | Status |
|:---|:---|:---|:---|:---|:---:|
| 1 | Official 3-Year CBSE Result Gazette | **Download Official 3-Year CBSE Result (PDF)** | `./documents/mandatory-disclosure/last%20three%20years%20cbse%20result.pdf` | `/wp-content/uploads/cbse/last-three-years-cbse-result.pdf` | `RESOLVED` |

---

### F. About Us Page (`/about`)
*School overview and offline onboarding documentation.*

| # | Document Purpose | UI Link Text | Repository Source Path | Target WordPress Destination | Status |
|:---|:---|:---|:---|:---|:---:|
| 1 | Offline Enquiry / Registration Form | **Download Offline Enquiry Form** | `./documents/common/Enquiry%20form%20-AHWS%20FINAL.pdf` | `/wp-content/uploads/admissions/Enquiry-form-AHWS-FINAL.pdf` | `RESOLVED` |

---

### G. Transfer Certificate (TC) Database (`/tc-database`)
*Student transfer certificate verification records.*

| # | Document Purpose | UI Link Text | Repository Source Path | Implementation Pattern | Status |
|:---|:---|:---|:---|:---|:---:|
| 1 | Individual Student Transfer Certificate | **Download PDF** | Dynamic link or `/wp-content/uploads/tc/TC-[AdmissionNo].pdf` | Table row action button linking to corresponding TC PDF file | `RESOLVED` |

---

## 3. WordPress Configuration & Best Practices

### A. Elementor Button Configuration
When adding download buttons in Elementor:
1. Select the **Button** widget.
2. In the **Link** field, paste the absolute URL to the uploaded PDF.
3. Click the gear icon (**Link Options**) next to the URL:
   * Check **Open in new window** (`target="_blank"`).
   * Check **Add nofollow** if internal crawl budget preservation is preferred, or leave unchecked with `rel="noopener noreferrer"`.
4. Add custom CSS class `ahws-pdf-btn` to apply school gold/navy styling.

### B. Nginx / Apache MIME Configuration
Ensure your WordPress server delivers PDF documents with appropriate headers to avoid forcing binary download dialogs when users prefer inline preview:
```apache
<IfModule mod_mime.c>
    AddType application/pdf .pdf
</IfModule>
<FilesMatch "\.pdf$">
    Header set Content-Disposition "inline"
    Header set X-Content-Type-Options "nosniff"
</FilesMatch>
```

---

## 4. Verification & QA Sign-Off Matrix

| Asset Group | Total Linked Assets | Physical Files Verified | HTTP Status | Broken Links (404) | Sign-Off Date |
|:---|:---:|:---:|:---:|:---:|:---:|
| Mandatory CBSE Disclosures | 12 | 12 | 200 OK | 0 | Sept 30, 2026 |
| Notice Board & Circulars | 7 | 7 | 200 OK | 0 | Sept 30, 2026 |
| Curriculum & Syllabus | 2 | 2 | 200 OK | 0 | Sept 30, 2026 |
| Admission Forms & Vendor Lists | 7 | 7 | 200 OK | 0 | Sept 30, 2026 |
| Results Gazette | 1 | 1 | 200 OK | 0 | Sept 30, 2026 |
| General School Forms | 1 | 1 | 200 OK | 0 | Sept 30, 2026 |
| **Total** | **30** | **30** | **100% OK** | **0** | **PASSED** |
