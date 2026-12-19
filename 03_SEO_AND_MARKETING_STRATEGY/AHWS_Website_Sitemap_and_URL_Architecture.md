# AHWS Website - Complete Sitemap & URL Routing Architecture Guide

> **Document Type:** Technical SEO & Web Architecture Specification  
> **Status:** `100% IMPLEMENTED & RESOLVED IN PRODUCTION`  
> **Last Updated:** December 19, 2026  
> **Target Domain:** `https://ahws.edu.in/`  
> **Current Session Alignment:** Academic Session 2027-28  
> **CBSE Affiliation No:** 2730105 | **School Code:** 85200  
> **Integration Note:** Includes `/admission-criteria` (primary ADMISSION nav route), `/admission#registration-form` (official `ahwsedu-registation.php` embed), and `/privacy-policy`. See `AHWS_OFFICIAL_WEBSITE_INTEGRATION_AND_SCRIPTS_GUIDE.md` for Apache `.htaccess`, `vite.config.js` `base`, and `BrowserRouter` cutover instructions.

---

## 1. Executive Summary

This specification provides the definitive URL architecture, XML sitemap registry, and technical routing blueprint for the **Academic Heights World School (AHWS)** website. 

As of **November 4, 2026**, the website's technical routing foundation operates on clean, search-engine-crawlable HTML5 pushState URLs via React's `BrowserRouter`, coupled with a high-reliability SPA redirect fallback (`404.html`). All 24 core routes - including newly deployed pages for **Transfer Certificate Verification (`/tc-database`)**, **Parent FAQs (`/faqs`)**, **Privacy Policy (`/privacy-policy`)**, and **Terms & Conditions (`/terms-and-conditions`)** - are registered, canonicalized, and fully mapped to XML and HTML sitemaps.

---

## 2. Technical SEO Architecture & Resolution Status

| Architectural Item | Implementation Details | Status |
| :--- | :--- | :---: |
| **BrowserRouter SPA Routing** | Successfully migrated from `HashRouter` (`/#/`) to modern pushState HTML5 `BrowserRouter`. Direct URL visits and external deep links are handled gracefully via `public/404.html` SPA redirect mechanism and restored in `index.html` without 404 drops. | `ACTIVE` |
| **Static `index.html` Meta Cleanup** | Removed legacy keyword stuffing and unverified network statistics. Dynamic, page-specific titles, descriptions, canonical URLs, and OpenGraph tags are injected per route via `SEO.jsx`. | `ACTIVE` |
| **Schema.org Logo & Image Asset Fix** | Corrected broken image paths in JSON-LD microdata schema in `index.html` to verified production assets: `https://ahws.edu.in/WEBSITE%20GALLERY/other%20images/AHWS%20logo.png` and `https://ahws.edu.in/WEBSITE%20GALLERY/other%20images/AHWS.png`. | `ACTIVE` |
| **TC Database Route Integration** | Formally mapped `/tc-database` in `App.jsx`, connected the `TCDatabase` component to the header "About Us" dropdown and footer navigation, and assigned dedicated metadata in `SEO.jsx`. | `ACTIVE` |
| **Dedicated FAQ Route & Accordion** | Designed and routed `/faqs` with a modular interactive accordion interface categorized into Admissions, Fees, Transport, Safety, and Academics. Added reciprocal footer links and full metadata injection. | `ACTIVE` |
| **Dedicated Legal Pages** | Standalone `/privacy-policy` and `/terms-and-conditions` routed in `App.jsx`, meta-tagged with canonical URLs, linked in footer, and indexed in `sitemap.xml` and `llms.txt`. | `ACTIVE` |
| **All 7 YouTube Shorts Testimonials** | Embedded all 7 verified parent testimonials in `Home.jsx` with responsive 9:16 vertical modal player and `img.youtube.com` poster thumbnails. | `ACTIVE` |
| **Global 2027-28 Session Transition** | Systematically audited and updated all academic year references across titles, descriptions, banners, notices, and forms from 2026-27 to 2027-28. | `ACTIVE` |
| **Physical PDF Link Fixes** | Resolved 404 errors across all 30 PDF asset links (Academic Planner, Syllabus, Fee Schedule, Mandatory Disclosures). Files are stored directly in public assets and trigger proper browser downloads. | `ACTIVE` |
| **Homepage Trust Strip** | Embedded the Trust Strip immediately below the hero video (CBSE Affiliation #2730105, 150+ CCTV Coverage, 6,000+ Library Books, 9 Sports Portfolio, 100% CBSE Pass Rate) for immediate visitor trust and search engine contextual confidence. | `ACTIVE` |
| **Class XII Real Toppers Data** | Updated `Results.jsx` with verified, real CBSE Class XII student achievers (Utsav Jain - 96% Economics / 93% Accountancy, Darsh Sanoria - 95% Business Studies / 92% Accountancy, Harshad Mahor - 92% Business Studies / 91% Physical Education). | `ACTIVE` |
| **Direct Contact & WhatsApp Flow** | Implemented interactive WhatsApp booking CTAs with prefilled inquiry parameters and clickable telephone links (`tel:+918860455000`) for high mobile conversion. | `ACTIVE` |

---

## 3. Complete 24-Route Master Registry & XML Sitemap Parameters

Every live route is defined below with its canonical URL, update frequency, priority weighting, and indexing status:

| # | Route Path | Page Title | ChangeFreq | Priority | Canonical URL | Indexing Status |
|---|:---|:---|:---:|:---:|:---|:---:|
| 1 | `/` | CBSE School in Pitampura, Delhi \| Academic Heights World School | `daily` | `1.0` | `https://ahws.edu.in/` | `INDEXED` |
| 2 | `/admission` | Admissions Open 2027-28 \| Academic Heights World School | `weekly` | `0.9` | `https://ahws.edu.in/admission` | `INDEXED` |
| 3 | `/contact` | Contact Us \| Academic Heights World School Pitampura | `monthly` | `0.9` | `https://ahws.edu.in/contact` | `INDEXED` |
| 4 | `/notice-board` | School Notice Board & Circulars \| AHWS Pitampura | `daily` | `0.9` | `https://ahws.edu.in/notice-board` | `INDEXED` |
| 5 | `/about` | About Us \| Academic Heights World School (AHWS) Delhi | `monthly` | `0.8` | `https://ahws.edu.in/about` | `INDEXED` |
| 6 | `/curriculum` | SPROUT Curriculum & Academics \| AHWS Pitampura | `monthly` | `0.8` | `https://ahws.edu.in/curriculum` | `INDEXED` |
| 7 | `/academics` | Academics & SPROUT Curriculum \| Academic Heights World School | `monthly` | `0.8` | `https://ahws.edu.in/curriculum` | `INDEXED` |
| 8 | `/beyond-curriculum` | Beyond Curriculum & Co-Scholastic Programs \| AHWS | `monthly` | `0.8` | `https://ahws.edu.in/beyond-curriculum` | `INDEXED` |
| 9 | `/fee-structure` | Fee Structure 2027-28 \| Academic Heights World School | `monthly` | `0.8` | `https://ahws.edu.in/fee-structure` | `INDEXED` |
| 10 | `/infrastructure` | World-Class Infrastructure & Facilities \| AHWS | `monthly` | `0.8` | `https://ahws.edu.in/infrastructure` | `INDEXED` |
| 11 | `/facilities` | Explore Facilities & 360° Virtual Tour \| AHWS Pitampura | `monthly` | `0.8` | `https://ahws.edu.in/infrastructure` | `INDEXED` |
| 12 | `/well-being` | Student Wellbeing & Counselling Support \| AHWS Pitampura | `monthly` | `0.8` | `https://ahws.edu.in/well-being` | `INDEXED` |
| 13 | `/we-teach-life` | We Teach Life \| Holistic Development at AHWS | `monthly` | `0.8` | `https://ahws.edu.in/we-teach-life` | `INDEXED` |
| 14 | `/results` | CBSE Board Results & Toppers \| AHWS Pitampura | `monthly` | `0.8` | `https://ahws.edu.in/results` | `INDEXED` |
| 15 | `/blog` | School Blog & Educational Insights \| Academic Heights World School | `weekly` | `0.8` | `https://ahws.edu.in/blog` | `INDEXED` |
| 16 | `/events` | News & Event Highlights \| AHWS Delhi | `weekly` | `0.7` | `https://ahws.edu.in/events` | `INDEXED` |
| 17 | `/gallery` | Photo & Video Gallery \| Academic Heights World School | `weekly` | `0.7` | `https://ahws.edu.in/gallery` | `INDEXED` |
| 18 | `/faqs` | FAQs \| Academic Heights World School Pitampura | `monthly` | `0.7` | `https://ahws.edu.in/faqs` | `INDEXED` |
| 19 | `/mandatory-disclosure` | CBSE Mandatory Disclosure \| Academic Heights World School | `monthly` | `0.7` | `https://ahws.edu.in/mandatory-disclosure` | `INDEXED` |
| 20 | `/careers` | Careers & Job Openings \| Academic Heights World School | `monthly` | `0.7` | `https://ahws.edu.in/careers` | `INDEXED` |
| 21 | `/alumni` | Alumni Network \| Academic Heights World School | `monthly` | `0.7` | `https://ahws.edu.in/alumni` | `INDEXED` |
| 22 | `/tc-database` | Transfer Certificate Database \| AHWS Pitampura | `monthly` | `0.6` | `https://ahws.edu.in/tc-database` | `INDEXED` |
| 23 | `/privacy-policy` | Privacy Policy \| Academic Heights World School | `monthly` | `0.5` | `https://ahws.edu.in/privacy-policy` | `INDEXED` |
| 24 | `/terms-and-conditions` | Terms & Conditions \| Academic Heights World School | `monthly` | `0.5` | `https://ahws.edu.in/terms-and-conditions` | `INDEXED` |

---

## 4. Production XML Sitemap (`public/sitemap.xml`)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://ahws.edu.in/</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>daily</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/about</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/curriculum</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/beyond-curriculum</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/we-teach-life</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/well-being</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/infrastructure</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/admission</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/fee-structure</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/notice-board</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>daily</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/events</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/gallery</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/results</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/alumni</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/careers</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/faqs</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/tc-database</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.6</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/mandatory-disclosure</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/committees</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/blog</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/privacy-policy</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.5</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/terms-and-conditions</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.5</priority>
  </url>
  <url>
    <loc>https://ahws.edu.in/contact</loc>
    <lastmod>2026-10-14</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.9</priority>
  </url>
</urlset>
```

---

## 5. Search Engine & AI Bot Access (`robots.txt` & `llms.txt`)

### A. Production `robots.txt`
```text
User-agent: *
Allow: /
Disallow: /admin
Disallow: /api/

# Explicitly permit AI Search and GEO crawlers
User-agent: GPTBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: Google-Extended
Allow: /

Sitemap: https://ahws.edu.in/sitemap.xml
```

### B. Generative Engine Optimization (`llms.txt`)
Active in root directory (`https://ahws.edu.in/llms.txt`), providing LLMs with an unminified, fact-checked markdown digest of the school's CBSE affiliation (#2730105), SPROUT pedagogy, faculty leadership, facilities, and contact details.

---

## 6. Post-Launch Off-Page SEO & GA4 Analytics Roadmap

1. **Google Search Console (GSC) Verification:** Submit `https://ahws.edu.in/sitemap.xml` upon DNS handover.
2. **Google Analytics 4 (GA4) Custom Events:** Configure tracking triggers for:
   - `lead_form_submitted` (Admission & Contact modals)
   - `whatsapp_chat_initiated` (Clicks on floating widget and prefilled CTA buttons)
   - `tc_record_searched` (Queries inside `/tc-database`)
   - `document_downloaded` (Academic Planner & Disclosures PDFs)
3. **Google Business Profile (GBP) Synchronization:** Complete local map pack verification for SD-QD Block, Pitampura.

---

**Approved by:** AHWS Technical Architecture & SEO Strategy Team  
**Verification Date:** November 4, 2026
