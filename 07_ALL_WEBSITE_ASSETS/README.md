# 07_ALL_WEBSITE_ASSETS
## Uncompressed Master Media, Document & External Asset Repository

**Last Updated:** November 4, 2026  
**Purpose:** Serves as the complete, uncompressed asset library for developers, media managers, and WordPress implementers.  
**CBSE Affiliation No:** 2730105 | **School Code:** 85200  

---

### 1. Asset Organization

`
07_ALL_WEBSITE_ASSETS/
│
├── documents/ # All official school PDFs & circulars (30 assets)
│ ├── AHWS Mandatory disclosures/ # CBSE Appendix IX statutory certificates & staff details
│ ├── Academic Planner (2026-27).pdf
│ ├── HVM Syllabus Class 1-12- 2026-27.pdf
│ ├── Enquiry form -AHWS FINAL.pdf
│ ├── POCSO ACT circular.pdf
│ └── SCHOOL EVENTS - DR REKHA.pdf
│
├── logos/ # Official brand crests & application icons
│ ├── AHWS logo.png
│ ├── Sprout logo.png
│ ├── 360 app logo .png
│ └── AHWS.png
│
├── photos_and_gallery/ # 510+ authentic school photos
│ ├── WEBSITE GALLERY/ # Categorized event, sports, and award photography
│ └── new AHWS Website Photos/ # Authentic photos cataloged by section (About, Home, etc.)
│
└── seo_and_root_files/ # Production SEO & server config assets
    ├── sitemap.xml # Production XML sitemap with all 24 routes
    ├── robots.txt # Crawler permissions allowing AI search bots
    ├── llms.txt # Context file for LLM search agents with 24 routes
    ├── 404.html # Single-Page Application (SPA) GitHub Pages redirect script
    ├── favicon.ico # Standard browser tab favicon
    └── favicon.png # High-resolution PNG favicon
`

---

### 2. Developer Usage Instructions

1. **For React Developers:**
   All files in this directory are exact copies of the live static assets served from 01_WEBSITE_SOURCE/public/.

2. **For WordPress Developers:**
   - Upload the entire contents of documents/ into WordPress Media > Add New.
   - Upload logos/AHWS logo.png as your primary site logo in Appearance > Customize > Site Identity.
   - Import photos from photos_and_gallery/ directly into Elementor image widgets and photo galleries.
   - Upload seo_and_root_files/favicon.ico under Site Icon.
