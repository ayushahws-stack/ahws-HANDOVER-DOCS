# Academic Heights World School (AHWS) - SEO & AI-Search Implementation Guide

This document is the definitive technical implementation guide for developers and digital agencies. It details how to implement the exact on-page SEO, Schema.org structured data, Core Web Vitals optimizations, and AI discovery standards (GEO) active on the AHWS web platform.

## Recommended WordPress Plugins
- **Primary SEO Plugin:** **RankMath SEO Pro** or **Yoast SEO Premium**
- **Schema & Structured Data:** RankMath Schema Builder or Schema Pro
- **Header & Code Injection:** WPCode (Insert Headers and Footers)

---

## 1. Global Technical SEO & Schema.org Structured Data

### A. School & LocalBusiness JSON-LD Schema
This structured data schema must be placed into the `<head>` of the website globally (or specifically on the Homepage). It enables rich snippets on Google, Google Maps knowledge graph integration, and verified citation by AI search engines.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": ["School", "EducationalOrganization", "LocalBusiness"],
  "@id": "https://ahws.edu.in/#school",
  "name": "Academic Heights World School (AHWS)",
  "alternateName": ["AHWS", "AHWS Pitampura", "Academic Heights World School Delhi"],
  "url": "https://ahws.edu.in/",
  "logo": "https://ahws.edu.in/WEBSITE%20GALLERY/other%20images/AHWS%20logo.png",
  "image": "https://ahws.edu.in/WEBSITE%20GALLERY/other%20images/AHWS.png",
  "description": "Academic Heights World School (AHWS) is a premier CBSE-affiliated Senior Secondary school in Pitampura, Delhi. Featuring NEP-2020 aligned SPROUT curriculum, AI & Robotics lab, 150 CCTV cameras, and 360° student support.",
  "telephone": "+91-8860455000",
  "email": "info@ahws.edu.in",
  "priceRange": "₹₹",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "SD - QD Block, Near TV Tower, Opposite Metro Pillar No: 319, Pitampura",
    "addressLocality": "Delhi",
    "postalCode": "110034",
    "addressCountry": "IN"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 28.694542,
    "longitude": 77.146475
  },
  "areaServed": [
    "Pitampura",
    "Rohini",
    "North West Delhi",
    "Delhi NCR"
  ],
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"],
      "opens": "08:00",
      "closes": "15:00"
    }
  ],
  "sameAs": [
    "https://www.facebook.com/profile.php?id=61555732875904",
    "https://www.instagram.com/ahws.official/",
    "https://www.youtube.com/@AcademicHeightsWorldSchool"
  ],
  "parentOrganization": {
    "@type": "EducationalOrganization",
    "name": "Bachpan Play School & Academic Heights Network"
  },
  "hasCredential": [
    {
      "@type": "EducationalOccupationalCredential",
      "credentialCategory": "CBSE Affiliation",
      "educationalLevel": "Senior Secondary (Class I to XII)",
      "identifier": "2730105"
    }
  ],
  "offers": {
    "@type": "Offer",
    "category": "K-12 Education",
    "description": "Nursery to Class XII CBSE Curriculum with SPROUT 7-Layer Learning Framework"
  }
}
</script>
```

### B. Global Meta & Link Elements
Ensure the following standard elements exist in `<head>` on all pages:
```html
<meta name="theme-color" content="#002147" />
<meta property="og:site_name" content="Academic Heights World School" />
<meta property="og:locale" content="en_IN" />
<link rel="icon" type="image/png" href="images/favicon.png" />
<link rel="apple-touch-icon" href="images/favicon.png" />
```

---

## 2. Complete Page-by-Page Metadata Registry

| Page / Route | Meta Title | Meta Description |
| :--- | :--- | :--- |
| **Home (`/`)** | CBSE School in Pitampura, Delhi \| Academic Heights World School | At Academic Heights World School Pitampura, our purpose is to nurture learners who are academically grounded, curious, and confident through conceptual, experiential, and competency-based learning. |
| **About Us (`/about`)** | About Us \| Academic Heights World School (AHWS) Delhi | Learn about Academic Heights World School leadership, mission, vision, and our 20+ year legacy in nurturing future-ready global leaders in Delhi. |
| **Curriculum (`/curriculum`)** | SPROUT Curriculum & Academics \| AHWS Pitampura | Explore the 7 Layers of SPROUT Curriculum, NEP 5+3+3+4 stage-wise education framework, Multiple Intelligences, and examination schedules at AHWS. |
| **Academics (`/academics`)** | Academics & SPROUT Curriculum \| Academic Heights World School | Comprehensive academic framework from Nursery to Class XII aligned with NEP 2020, experiential learning, and SPROUT 7-layer pedagogy. |
| **Beyond Curriculum (`/beyond-curriculum`)** | Beyond Curriculum & Co-Scholastic Programs \| AHWS | Discover Decode Startup, Wordsworth Digital Language Lab, Theater & Performing Arts, Sports Excellence, and 21st Century Skills at AHWS. |
| **Admissions (`/admission`)** | Admissions Open 2027-28 \| Academic Heights World School | Apply for admission at Academic Heights World School, Pitampura for Nursery to Class XII. Online enquiry, eligibility criteria, and fee structure. |
| **Fee Structure (`/fee-structure`)** | Fee Structure 2027-28 \| Academic Heights World School | Official fee breakdown for Academic Heights World School, Pitampura, Delhi. Admission fee, tuition fee, annual charges, and payment guidelines. |
| **Infrastructure (`/infrastructure`)** | World-Class Infrastructure & Facilities \| AHWS | Explore AHWS campus facilities: 150 CCTV cameras, 6,000+ book library, Science & AI Robotics labs, Basketball courts, and air-conditioned smart classrooms. |
| **Facilities Virtual Tour (`/facilities`)** | Explore Facilities & 360° Virtual Tour \| AHWS Pitampura | Explore AHWS campus facilities and upcoming 360° virtual reality campus tour. Library, Science & AI Labs, Sports Arena, and Smart Classrooms. |
| **Wellbeing (`/well-being`)** | Student Wellbeing & Counselling Support \| AHWS Pitampura | Learn about student mental health, emotional wellness, parent coaching, and guidance under in-house counsellor Dr. Rashmi Bajaj Singh (28+ years experience) at AHWS. |
| **We Teach Life (`/we-teach-life`)** | We Teach Life \| Holistic Development at AHWS | Explore how AHWS imparts life skills, emotional intelligence, and real-world leadership qualities through the We Teach Life initiative. |
| **School Blog (`/blog`)** | School Blog & Educational Insights \| Academic Heights World School | Articles on 21st-century schooling, NEP 2020 pedagogical practices, parenting tips, AI & STEM education from Academic Heights World School, Pitampura. |
| **Photo Gallery (`/gallery`)** | Photo & Video Gallery \| Academic Heights World School | View photos and videos of AHWS Sports Day, Annual Celebrations, Science Exhibitions, Achievers, and vibrant campus life. |
| **Events Highlights (`/events`)** | News & Event Highlights \| AHWS Delhi | Stay updated with news coverage, cultural festivals, sports meets, and photo highlights of events at Academic Heights World School. |
| **Notice Board (`/notice-board`)** | School Notice Board & Circulars \| AHWS Pitampura | Official AHWS Notice Board, Academic Calendar 2027-28, upcoming event dates, PTM schedules, and downloadable school circulars. |
| **CBSE Results (`/results`)** | CBSE Board Results & Toppers \| AHWS Pitampura | Celebrate Class X & XII CBSE Board exam toppers, 100% pass rate records, and academic excellence achievements at AHWS. |
| **School Committees (`/committees`)** | Safety & School Committees \| AHWS Pitampura | View official CBSE mandatory school committees: POSH Sexual Harassment Committee, POCSO Child Protection, Anti-Bullying, Safety, and Tobacco Control. |
| **Mandatory Disclosure (`/mandatory-disclosure`)** | CBSE Mandatory Disclosure \| Academic Heights World School | Public transparency documents as per CBSE guidelines: Affiliation letters, NOC, Society registration, Building Safety, Fire Safety, and DEO certificates. |
| **Careers (`/careers`)** | Careers & Job Openings \| Academic Heights World School | Join the team at AHWS Pitampura. We are recruiting PGT, TGT, PRT teachers, administrative staff, and sports coaches. |
| **Alumni (`/alumni`)** | Alumni Network \| Academic Heights World School | Connect with distinguished AHWS alumni excelling in IITs, AIIMS, sports, and corporate leadership. Register for the AHWS Alumni Network. |
| **Contact Us (`/contact`)** | Contact Us \| Academic Heights World School Pitampura | Get in touch with AHWS Pitampura. Phone: 011-49402170 / 8860455000, Email: info@ahws.edu.in, Address: SD-QD Block, Near TV Tower, Pitampura, Delhi. |
| **FAQs (`/faqs`)** | FAQs \| Academic Heights World School Pitampura | Frequently asked questions about AHWS admissions, fees, transport, safety, curriculum, and school life. Get answers to parent queries about Academic Heights World School. |
| **TC Database (`/tc-database`)** | Transfer Certificate Database \| AHWS Pitampura | Search and download student Transfer Certificates (TC) officially issued by Academic Heights World School. |

---

## 3. Structural & Accessibility Requirements

### A. Single H1 Tag Per Page
Every page must render strictly **one `<h1>` tag**, reserved for the primary title (handled by `PageBanner` or top hero). Subsections must strictly use `<h2>` and `<h3>` tags in logical hierarchy.

### B. Image Alt Text & Fallback Handling
Every image in the Media Library must include contextual Alt text describing the subject (e.g., `alt="Academic Heights World School Basketball Arena"`). In code implementations, fallback image handlers with infinite-loop suppression should be implemented:
```javascript
onError={(e) => {
  if (fallback && e.currentTarget.src !== fallback) {
    e.currentTarget.onerror = null;
    e.currentTarget.src = fallback;
  }
}}
```

### C. Breadcrumbs JSON-LD Schema
Every non-homepage route must inject a valid `BreadcrumbList` schema:
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://ahws.edu.in/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "About Us",
      "item": "https://ahws.edu.in/about"
    }
  ]
}
```

---

## 4. Generative Engine Optimization (GEO) & AI Search Standards

AI engines (such as Perplexity, ChatGPT Search, Claude, and Google Gemini) retrieve information directly from clear text files and structured Markdown:

1. **`llms.txt` Standard:** Maintain a comprehensive `llms.txt` in the root public directory (`https://ahws.edu.in/llms.txt`) detailing the school's legal entity, CBSE code, academic stages, differentiators, and route index.
2. **`robots.txt` Permissions:** Do NOT block AI search bots (`GPTBot`, `PerplexityBot`, `ClaudeBot`, `Google-Extended`). Permit crawl access in `robots.txt`.
3. **Conversational Entity Clarity:** Content sections should start with clear definitional sentences (e.g., *"Academic Heights World School is a CBSE-affiliated Senior Secondary school located in Pitampura, New Delhi."*) to maximize direct citation in AI answers.

---

## 5. Technical SEO Accomplishments & Resolution Log (As of September 30, 2026)

All critical on-page, structural, and technical SEO action items identified during development and audits have been officially implemented and verified in the production source codebase (`01_WEBSITE_SOURCE`):

| Technical Item | Implementation Details | Status |
| :--- | :--- | :--- |
| **BrowserRouter SPA Routing Migration** | Migrated the React single-page application from `HashRouter` (`/#/`) to modern HTML5 `BrowserRouter` (`/clean-urls`). Integrated a customized SPA redirect hack using `public/404.html` and a URL recovery script in `index.html` to guarantee clean indexation and prevent 404 drops on GitHub Pages / static servers. | `RESOLVED` |
| **Static `index.html` Meta Cleanup** | Removed legacy keyword stuffing (e.g., redundant "Best CBSE School" repetitions, unverified nationwide network statistics) from the static HTML boilerplate. Dynamic, page-specific titles, descriptions, canonical URLs, and OpenGraph tags are now injected per route via `SEO.jsx` (powered by `react-helmet-async`). | `RESOLVED` |
| **Schema.org Logo & Image Asset Fix** | Corrected the broken `/images/logo.webp` and `/images/AHWS.png` paths inside the JSON-LD microdata schema in `index.html` to direct to verified production assets: `https://ahws.edu.in/WEBSITE%20GALLERY/other%20images/AHWS%20logo.png` and `https://ahws.edu.in/WEBSITE%20GALLERY/other%20images/AHWS.png`. | `RESOLVED` |
| **TC Database Route Integration** | Formally mapped `/tc-database` in `App.jsx`, connected the `TCDatabase` component to the header "About Us" dropdown and footer navigation, and assigned dedicated metadata in `SEO.jsx`. | `RESOLVED` |
| **Dedicated FAQ Route & Accordion** | Designed and routed `/faqs` with a modular interactive accordion interface categorized into Admissions, Fees, Transport, Safety, and Academics. Added reciprocal footer links and full metadata injection. | `RESOLVED` |
| **Global 2027-28 Session Transition** | Systematically audited and updated all academic year references across titles, descriptions, banners, notices, and forms from 2026-27 to 2027-28. | `RESOLVED` |
| **Physical PDF Link Fixes** | Resolved 404 errors across all PDF asset links (Academic Planner, Syllabus, Fee Schedule, Mandatory Disclosures). Files are stored directly in public assets and trigger proper browser downloads. | `RESOLVED` |
| **Homepage Trust Strip & Conversion Signals** | Embedded the 5-point Trust Strip immediately below the hero video (CBSE Affiliation #2730105, 150+ CCTV Coverage, 6,000+ Library Books, 9 Sports Portfolio, 100% CBSE Pass Rate) for immediate visitor trust and search engine contextual confidence. | `RESOLVED` |
| **Class XII Real Toppers Data** | Updated `Results.jsx` with verified, real CBSE Class XII student achievers (Utsav Jain - 96% Economics / 93% Accountancy, Darsh Sanoria - 95% Business Studies / 92% Accountancy, Harshad Mahor - 92% Business Studies / 91% Physical Education). | `RESOLVED` |
| **Direct Contact & WhatsApp Flow** | Implemented interactive WhatsApp booking CTAs with prefilled inquiry parameters and clickable telephone links (`tel:8860455000`) for high mobile conversion. | `RESOLVED` |

---

## 6. Marketing Telemetry, Meta Pixel & GA4 Analytics Roadmap

### A. Mandatory Dev Team Analytics & Pixel Requirement
> **Developer Requirement:** Ensure your Meta Pixel and Google Analytics 4 (GA4) are active on your website.

1. **Meta Pixel (Facebook Pixel) Activation:**
   - **Dev Action:** Inject active Meta Pixel script into the global website `<head>`.
   - **Conversion Events:** Map `Lead`, `Contact`, and `PageView` events to track social media ad conversions and parent retargeting campaigns.

2. **Google Analytics 4 (GA4) Property Setup:**
   - **Dev Action:** Deploy the official GA4 measurement container (`G-XXXXXXXXXX`) via Google Tag Manager or direct `<head>` script injection.
   - **Custom Event Tracking:** Configure automated event triggers for:
     - `generate_lead` (Submission of Admission Enquiry Modal and Contact Form)
     - `click_whatsapp` (Clicks on floating WhatsApp widget and modal buttons)
     - `download_file` (Downloads of Academic Planner, Syllabus, and Mandatory Disclosures PDFs)
     - `search_tc` (Queries executed inside the `/tc-database` search bar)

3. **Google Search Console (GSC):** Verify ownership via DNS TXT record or HTML meta tag and submit updated `sitemap.xml`.

### B. Google Business Profile (GBP) & Local Map Pack Optimization (PENDING)
- [ ] **GBP Claim & Verification:** Claim the official Google Business Profile for Academic Heights World School at `SD - QD Block, Near TV Tower, Opposite Metro Pillar No: 319, Pitampura, Delhi 110034`.
- [ ] **Local NAP Consistency:** Ensure identical Name, Address, and Phone across Justdial, Sulekha, IndiaMart, and Delhi school portals.
- [ ] **Review Generation Drive:** Implement a structured campaign encouraging parents to leave authentic 5-star Google reviews mentioning key facilities (Robotics Lab, Sports Arena, Safety).

### D. Ad Campaign & Legal Compliance Technical Audit (Dev Team Task)
- [ ] **Privacy Policy & Terms Links:** Google Ads and Meta Ads require an explicit Privacy Policy link on all lead landing pages. Ensure `/privacy-policy` and `/terms-and-conditions` are published and linked in the website footer.
- [ ] **1200x630px Social Share Banner (`og:image`):** Supply and link a high-resolution 1200x630px social banner (`ahws-social-banner.png`) inside `<SEO />` for rich link preview cards on WhatsApp, Facebook, LinkedIn, and Twitter.
- [ ] **Anti-Spam reCAPTCHA v3 Integration:** Implement Google reCAPTCHA v3 or Cloudflare Turnstile on the Admission Enquiry modal and Contact form to stop bot submissions from polluting analytics telemetry.

---

**Document Version:** 4.1 (Updated October 8, 2026)  
**Approved by:** AHWS Technical, SEO & Marketing Management Team
