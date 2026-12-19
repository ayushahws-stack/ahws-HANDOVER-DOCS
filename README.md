# Academic Heights World School (AHWS) — Official Handover & Repository Architecture

> **Interactive Visual Flowchart (Open in Browser):** [`AHWS_FLOWCHART.html`](./AHWS_FLOWCHART.html) (or preview via [HTMLPreview](https://htmlpreview.github.io/?https://github.com/ayushahws-stack/ahws-HANDOVER-DOCS/blob/main/AHWS_FLOWCHART.html))  
> **Architecture Specification XML:** [`AHWS_REPOSITORIES_ARCHITECTURE_FLOWCHART.xml`](./AHWS_REPOSITORIES_ARCHITECTURE_FLOWCHART.xml) — Machine-readable map of all 3 repositories, routes, scripts, Google Form endpoints, and active assets.

### Repository Links
- **Code Repository (Source):** [https://github.com/ayushahws-stack/ahws-WEBSITE-code-base-](https://github.com/ayushahws-stack/ahws-WEBSITE-code-base-) (`main` | Commit `89e799b`)
- **Deploy Repository (Compiled Build):** [https://github.com/ayushahws-stack/ahws_WEBSITE-](https://github.com/ayushahws-stack/ahws_WEBSITE-) (`main` | Commit `1aed7eb` | Live: [https://ayushahws-stack.github.io/ahws_WEBSITE-/](https://ayushahws-stack.github.io/ahws_WEBSITE-/))
- **Handover Repository (Docs & Active Assets):** [https://github.com/ayushahws-stack/ahws-HANDOVER-DOCS](https://github.com/ayushahws-stack/ahws-HANDOVER-DOCS) (`main`)

---

## 1. End-to-End 3-Repository & Official Domain Flowchart

```mermaid
flowchart TB
    subgraph DEV["1. Code Repository (ahws-WEBSITE-code-base-)"]
        SRC["01_WEBSITE_SOURCE\nReact 18 + Vite 5 (Commit: 89e799b)"]
        LINT["npm run lint\n(eslint src --max-warnings 0)"]
        BUILD["npm run build\n(vite build -> dist/assets/index-D8q75Bhr.js)"]
        SRC --> LINT --> BUILD
    end

    subgraph DEPLOY["2. Deploy Repository (ahws_WEBSITE-)"]
        DIST["AHWS_Website_Click_And_Play v7\nMirrored dist/ (Commit: 1aed7eb)"]
        GHPAGES["GitHub Pages CI/CD\nhttps://ayushahws-stack.github.io/ahws_WEBSITE-/"]
        DIST --> GHPAGES
    end

    subgraph OFFICIAL["3. Official Domain & External Backends (ahws.edu.in)"]
        PHP["Official PHP Registration & Payment\nhttps://ahws.edu.in/old/ahwsedu-registation.php"]
        GFORMS["4 Google Forms + Google Sheets\n(Quick Enquiry, Tour, Careers, Alumni)"]
        TOUR["360° Virtual Campus Tour\nhttps://ahwschool.dharamgraphics.in/"]
        PORTAL["360° App & Fee Portal\nhttps://ah5000.skeducations.com/"]
        WA["WhatsApp Desk\nhttps://wa.me/918860455000"]
        PDFS["Official PDFs & Book Vendors List\nbook-vendors-list-2026.pdf / AHWS-USPs-final.pdf"]
    end

    subgraph HANDOVER["4. Handover Repository (ahws-HANDOVER-DOCS)"]
        HOREPO["02_HANDOVER_DOCS final\nDocs, Scripts Guide & Active Assets"]
        XML["AHWS_REPOSITORIES_ARCHITECTURE_FLOWCHART.xml"]
        HOREPO --- XML
    end

    BUILD -->|"robocopy /MIR"| DIST
    GHPAGES -->|"iframe + Full Page"| PHP
    GHPAGES -->|"fetch(no-cors, keepalive)"| GFORMS
    GHPAGES -->|"Click-to-unlock iframe + Nav"| TOUR
    GHPAGES -->|"External Login / Fee Link"| PORTAL
    GHPAGES -->|"Prefilled Redirect"| WA
    GHPAGES -->|"Direct Download / View"| PDFS
    SRC -.->|"Documented & Mirrored"| HOREPO
    DIST -.->|"SHAs & Bundle Synced"| HOREPO
```

---

## 2. Detailed Code Repository Flowchart (`ahws-WEBSITE-code-base-`)

```mermaid
flowchart LR
    ENTRY["index.html\n(CSP, JSON-LD, SPA Decoder)\n+ public/404.html"] --> MAIN["src/main.jsx\n-> src/App.jsx\n(BrowserRouter basename=/ahws_WEBSITE-/)"]

    subgraph GLOBAL["Global Layout & Overlays (Mounted on Every Route)"]
        HDR["Header.jsx\nTopbar + Nav + Smooth Gliding Dropdowns"]
        FTR["Footer.jsx\nQuick Links + Privacy Policy + Contacts"]
        FLT["FloatingEnquiry.jsx\nModal (480px / 92vh) -> QuickEnquiryForm"]
        WAW["WhatsAppWidget.jsx + BackToTop.jsx\n+ GlobalImageLightbox.jsx + SEO.jsx"]
    end

    subgraph CORE_PAGES["Core Website Pages (src/pages/)"]
        P_HOME["Home.jsx (/)\nHero, Facilities, 360° Tour, USPs, Timeline, 7 Shorts"]
        P_ABOUT["About.jsx (/about)\nLeadership, Journey, Why AHWS, 360° App"]
        P_CRIT["AdmissionCriteria.jsx (/admission-criteria)\nPrimary ADMISSION Nav Target"]
        P_ADM["Admission.jsx (/admission#registration-form)\nOfficial PHP Registration Iframe"]
        P_CURR["Curriculum.jsx (/curriculum, /academics)\nSPROUT, Balvatika Themes, Textbooks"]
        P_CAMP["Infrastructure.jsx (/infrastructure, /facilities)\nGallery.jsx (/gallery) + BeyondCurriculum.jsx"]
        P_WELL["Wellbeing.jsx (/well-being)\nUnified Wellness & Counselling Team"]
        P_INFO["MandatoryDisclosure.jsx + FeeStructure.jsx\nCommittees.jsx + TCDatabase.jsx + Results.jsx"]
        P_ENG["Careers.jsx + Alumni.jsx + ContactUs.jsx\nFAQPage.jsx + Blog.jsx + PrivacyPolicy.jsx"]
    end

    subgraph SCRIPTS["Scripts, Constants & Utilities"]
        GF["src/utils/googleForm.js\nURLSearchParams + keepalive POST"]
        CLS["src/constants/classes.js\nCLASS_OPTIONS (Balvatika 1-2, Class 1-12)"]
        USP["src/components/USPPillarsSection.jsx\n8-Pillar Wheel (25s Overview / 30s USP)\n+ Download AHWS-USPs-final.pdf"]
        CV["src/components/CampusVisitCTA.jsx\nSchedule Your Tour Modal + URL Trigger"]
    end

    MAIN --> GLOBAL
    MAIN --> CORE_PAGES
    P_HOME --> USP
    P_ABOUT --> USP
    P_HOME --> GF
    FLT --> GF
    P_ENG --> GF
    CV --> GF
    CLS --> GF
```

---

## 3. Detailed Handover Repository Flowchart (`ahws-HANDOVER-DOCS`)

```mermaid
flowchart TB
    ROOT["02_HANDOVER_DOCS final (ahws-HANDOVER-DOCS)"]

    ROOT --> R_FILES["Root Master Guides"]
    R_FILES --> XML["AHWS_REPOSITORIES_ARCHITECTURE_FLOWCHART.xml\n(Full XML Blueprint)"]
    R_FILES --> IDX["00_HANDOVER_INDEX.md\n(v7.0 Dashboard & Catalog)"]
    R_FILES --> INT["AHWS_OFFICIAL_WEBSITE_INTEGRATION_AND_SCRIPTS_GUIDE.md\n(Step-by-Step Script & ahws.edu.in Guide)"]
    R_FILES --> LNK["AHWS_MASTER_WEBSITE_LINKS_DIRECTORY.md\n(Routes, Google Forms, PDFs, Portals)"]
    R_FILES --> DEV["DEVELOPER_IMPLEMENTATION_PLAN.md\n(Setup & CI/CD Roadmap)"]

    ROOT --> F1["01_EXECUTIVE_AND_AUDIT_REPORTS/"]
    F1 --> F1_A["AHWS_Codebase_Verification_Report.md\nAHWS_Website_Gap_Analysis.md"]
    F1 --> F1_B["Project Handover Document.md\nUI-UX-Audit-Report.md"]

    ROOT --> F2["02_WORDPRESS_DEVELOPER_PACKAGE/"]
    F2 --> F2_A["WORDPRESS_RECREATION_BLUEPRINT.md\nAHWS_Site_Architecture_Guide.md\nWebsite-Sitemap.md"]
    F2 --> F2_B["AHWS_Page_Copy.md\nAHWS_Documents_Mapping.md\nCSS_STYLESHEETS/*"]

    ROOT --> F3["03_SEO_AND_MARKETING_STRATEGY/"]
    F3 --> F3_A["AHWS_Website_Sitemap_and_URL_Architecture.md\nAHWS_SEO_Implementation_Guide.md\nSEO_Optimization_Report.md"]
    F3 --> F3_B["AHWS_SEO_Keywords*.xlsx\nAHWS_365_Blog_Topics.csv"]

    ROOT --> F4["04_MEDIA_AND_DATA_ASSETS/"]
    F4 --> F4_A["AHWS_Data_Collection_Tracker.md / .xlsx\nAHWS_Website_Image_Checklist.md / .xls"]

    ROOT --> F7["07_ALL_WEBSITE_ASSETS/ (Pruned: Active Assets Only)"]
    F7 --> F7_D["documents/ (30 Active PDFs + AHWS-USPs-final.pdf)"]
    F7 --> F7_I["images/ (Active Page & Gallery Photos Only)"]
    F7 --> F7_L["logos/ (AHWS, Sprout, Favicon)"]
    F7 --> F7_S["seo_and_root_files/ (sitemap.xml, robots.txt, llms.txt, 404.html)"]
```

---

## 4. Quick Navigation

| Document | Purpose |
| :--- | :--- |
| [`AHWS_REPOSITORIES_ARCHITECTURE_FLOWCHART.xml`](./AHWS_REPOSITORIES_ARCHITECTURE_FLOWCHART.xml) | Machine-readable XML map of all 3 repositories, routes, scripts, and assets |
| [`00_HANDOVER_INDEX.md`](./00_HANDOVER_INDEX.md) | Master v7.0 handover index and deliverable catalog |
| [`AHWS_OFFICIAL_WEBSITE_INTEGRATION_AND_SCRIPTS_GUIDE.md`](./AHWS_OFFICIAL_WEBSITE_INTEGRATION_AND_SCRIPTS_GUIDE.md) | Step-by-step guide to connect every script and deploy to `ahws.edu.in` |
| [`AHWS_MASTER_WEBSITE_LINKS_DIRECTORY.md`](./AHWS_MASTER_WEBSITE_LINKS_DIRECTORY.md) | Complete directory of internal routes, PDFs, Google Forms, and portals |
| [`DEVELOPER_IMPLEMENTATION_PLAN.md`](./DEVELOPER_IMPLEMENTATION_PLAN.md) | Technical setup, build, and deployment roadmap |
