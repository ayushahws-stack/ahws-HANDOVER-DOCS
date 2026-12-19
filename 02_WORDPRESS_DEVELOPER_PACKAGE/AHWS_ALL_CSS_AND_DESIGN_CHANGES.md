# ACADEMIC HEIGHTS WORLD SCHOOL (AHWS)
## Complete CSS Architecture, Design System & Code Modification Catalog

**Document Target:** Front-End Developers, WordPress Implementers, UI/UX Engineers  
**Last Updated:** November 4, 2026  
**Status:** 100% PRODUCTION VERIFIED  
**Academic Session:** 2027-28  

---

## 1. Executive Summary of Visual & CSS Transformations

This document catalogs **every CSS rule, design token, button geometry standard, and layout enhancement** made across the AHWS web application.

### Key Anti-Vibe & Craft Overhauls:
1. **Pill-Shape Button Elimination:**
   - Replaced all `border-radius: 9999px` / `50px` pill buttons with strict 6px/8px architectural geometry (`--border-radius-sm: 6px`, `--border-radius-md: 8px`).
2. **Color Palette Purification:**
   - Eliminated all artificial purple/indigo startup gradients.
   - Grounded exclusively in authentic school identity:
     - Primary Deep Navy: `#1B2A4A` (or `#002147`)
     - Warm Academic Gold: `#D4AF37` (or `#FFC700`)
     - Light Neutral: `#F8FAFC`
     - Slate Dark: `#0F172A`
3. **Micro-Interaction Physics (Emil Kowalski Method):**
   - Tactile active press: `:active { transform: scale(0.97); }` applied to buttons and cards.
   - Transition speeds standardized to <= 300ms using `cubic-bezier(0.16, 1, 0.3, 1)` or `ease-out`.
   - Data figures formatted with `font-variant-numeric: tabular-nums`.
4. **Zero-Emoji Rule:**
   - Replaced all emojis in headings, badges, and cards with vector SVGs.
5. **Parent Video Testimonials (Shorts Grid & Modal Player):**
   - Centered 3+3+1 grid presentation across viewports.
   - Dedicated 9:16 vertical aspect ratio video modal player with responsive iframe embeds.
6. **Mobile Viewport & Overflow Hygiene:**
   - Strict `overflow-x: hidden` on root containers.
   - Mobile table containers wrapped with `overflow-x: auto; -webkit-overflow-scrolling: touch;`.

---

## 2. Global CSS Variables & Token Architecture (`src/index.css`)

```css
:root {
  /* Brand Color Palette */
  --primary: #1B2A4A; /* Deep Oxford Navy */
  --secondary: #D4AF37; /* Warm Academic Gold */
  --accent: #C5A028; /* Accent Gold Hover */
  --white: #ffffff; /* Pure Surface White */
  --light-bg: #f8fafc; /* Cool Light Gray Surface */
  --text-dark: #0f172a; /* High-contrast Slate Black */
  --text-muted: #475569; /* Slate 600 Muted Copy */
  --border: #e2e8f0; /* Subtle Surface Border */

  /* Elevation Shadows */
  --shadow-sm: 0 2px 8px rgba(27, 42, 74, 0.06);
  --shadow: 0 4px 24px rgba(27, 42, 74, 0.10);
  --shadow-hover: 0 8px 40px rgba(27, 42, 74, 0.18);

  /* Geometry & Border Radii (STRICTLY NO PILL BUTTONS) */
  --border-radius-sm: 6px; /* Button Standard Radius */
  --border-radius-md: 8px; /* Card Standard Radius */
  --radius: 8px; /* Default Border Radius */
  --radius-lg: 12px; /* Large Container Radius */

  /* Micro-Interaction Transitions */
  --transition: all 0.2s cubic-bezier(0.16, 1, 0.3, 1);
  --font-main: 'Montserrat', 'Inter', -apple-system, sans-serif;
}
```

---

## 3. Button Design Specifications (Anti-Vibe Standard)

### Primary Button (`.btn-primary-ahws`)
```css
.btn-primary-ahws {
  display: inline-block;
  background: var(--primary);
  color: var(--white);
  padding: 14px 32px;
  border-radius: 6px; /* 6px Architectural Geometry */
  font-weight: 700;
  font-size: 1rem;
  letter-spacing: 0.5px;
  cursor: pointer;
  border: none;
  transition: var(--transition);
  text-transform: uppercase;
}

.btn-primary-ahws:hover {
  background: var(--secondary);
  color: var(--primary);
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(212, 175, 55, 0.35);
}

.btn-primary-ahws:active {
  transform: scale(0.97); /* Tactile Press */
}
```

### Secondary Button (`.btn-secondary-ahws`)
```css
.btn-secondary-ahws {
  display: inline-block;
  background: var(--secondary);
  color: var(--primary);
  padding: 14px 32px;
  border-radius: 6px; /* 6px Architectural Geometry */
  font-weight: 700;
  font-size: 1rem;
  cursor: pointer;
  border: none;
  transition: var(--transition);
  text-transform: uppercase;
}

.btn-secondary-ahws:hover {
  background: var(--primary);
  color: var(--white);
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(27, 42, 74, 0.3);
}

.btn-secondary-ahws:active {
  transform: scale(0.97);
}
```

### Outline Button (`.btn-outline`)
```css
.btn-outline {
  display: inline-block;
  padding: 12px 28px;
  background: transparent;
  color: var(--primary);
  border: 2px solid var(--primary);
  border-radius: 6px;
  font-weight: 700;
  cursor: pointer;
  transition: var(--transition);
  text-align: center;
  font-size: 0.95rem;
}

.btn-outline:hover {
  background: var(--primary);
  color: var(--white);
  transform: translateY(-2px);
  box-shadow: var(--shadow);
}

.btn-outline:active {
  transform: scale(0.97);
}
```

---

## 4. Homepage Custom Components CSS (`src/pages/Home.css`)

### 1. Navy Trust Strip Component
```css
.trust-strip {
  background: var(--primary);
  color: var(--white);
  padding: 28px 0;
  border-bottom: 3px solid var(--secondary);
}

.trust-strip-grid {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 20px;
  text-align: center;
}

.trust-item .trust-number {
  display: block;
  font-size: clamp(1.8rem, 2.5vw, 2.4rem);
  font-weight: 800;
  color: var(--secondary);
  font-variant-numeric: tabular-nums;
  line-height: 1.1;
}

.trust-item .trust-label {
  display: block;
  font-size: 0.85rem;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.9);
  margin-top: 4px;
  letter-spacing: 0.3px;
}

@media (max-width: 900px) {
  .trust-strip-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 540px) {
  .trust-strip-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

### 2. Parent YouTube Shorts Video Testimonials Grid & Modal Player
```css
/* Testimonial Video Cards */
.video-testimonials-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 28px;
  justify-content: center;
}

/* Center single leftover card in row */
.video-testimonial-card:last-child:nth-child(3n + 1) {
  grid-column: 2 / 3;
}

.video-testimonial-card {
  background: #ffffff;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  cursor: pointer;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
  position: relative;
}

.video-testimonial-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 30px rgba(27, 42, 74, 0.18);
}

.video-testimonial-card:active {
  transform: scale(0.98);
}

/* 9:16 Vertical Modal Box */
.video-modal-box.is-shorts-modal {
  max-width: 440px;
  width: 92%;
  padding: 0;
  background: #ffffff;
  border-radius: 12px;
  overflow: hidden;
}

.video-modal-player-wrap.is-shorts-player {
  position: relative;
  width: 100%;
  padding-bottom: 177.77%; /* 9:16 Vertical Ratio */
  background: #000;
}

.video-modal-player-wrap.is-shorts-player iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border: none;
}

/* Accessible Close Button */
.video-modal-close {
  position: absolute;
  top: 14px;
  right: 14px;
  width: 36px;
  height: 36px;
  background: rgba(0, 0, 0, 0.08);
  border: none;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: background 0.2s, color 0.2s;
  z-index: 10;
  color: #334155;
}

.video-modal-close:hover {
  background: #ef4444;
  color: #ffffff;
}
```

---

## 5. Legal Pages CSS (`src/pages/LegalPages.css`)

```css
.legal-page {
  background: #f8fafc;
  min-height: 80vh;
}

.legal-section {
  padding: 60px 0 80px;
}

.legal-container {
  max-width: 900px;
  margin: 0 auto;
  background: #ffffff;
  padding: 48px;
  border-radius: 8px;
  box-shadow: 0 4px 24px rgba(27, 42, 74, 0.06);
  border: 1px solid #e2e8f0;
}

.legal-header {
  border-bottom: 2px solid #e2e8f0;
  padding-bottom: 24px;
  margin-bottom: 32px;
}

.legal-header h1 {
  color: var(--primary);
  font-size: 2.2rem;
  font-weight: 800;
  margin-bottom: 8px;
}

.legal-meta {
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 0.9rem;
  color: #64748b;
  font-weight: 500;
}

.legal-callout {
  background: #f1f5f9;
  border-left: 4px solid var(--secondary);
  padding: 20px 24px;
  border-radius: 0 6px 6px 0;
  margin-bottom: 32px;
  font-size: 1.05rem;
  line-height: 1.7;
  color: #1e293b;
}

.legal-body h2 {
  color: var(--primary);
  font-size: 1.4rem;
  font-weight: 700;
  margin: 36px 0 16px;
}

.legal-body h3 {
  color: #334155;
  font-size: 1.1rem;
  font-weight: 600;
  margin: 20px 0 10px;
}

.legal-body p {
  color: #334155;
  line-height: 1.8;
  margin-bottom: 16px;
}

.legal-body ul {
  margin: 12px 0 24px 20px;
  list-style-type: disc;
}

.legal-body li {
  color: #334155;
  line-height: 1.7;
  margin-bottom: 8px;
}

@media (max-width: 768px) {
  .legal-container {
    padding: 28px 20px;
  }
  .legal-header h1 {
    font-size: 1.75rem;
  }
}
```

---


---

## 7. Mobile Viewport Optimization & Responsive Hardening (November 4, 2026)

This section specifies the mobile-first responsive hardening rules implemented across key components to eliminate overflow, text collision, and modal cutoffs.

### 1. Announcement Ticker Mobile Geometry (`AnnouncementTicker.css`)
```css
@media (max-width: 640px) {
  .ticker-label {
    padding: 6px 10px;
    font-size: 0.7rem;
  }
  /* Hide polygon chevron that overflows on narrow viewports */
  .ticker-label::after {
    display: none;
  }
  .ticker-content {
    padding-left: 10px;
  }
  .ticker-label span:last-child {
    display: none;
  }
  .ticker-item {
    font-size: 0.8rem;
  }
}
```

### 2. Gallery Masonry Grid & Card Legibility (`Gallery.css`)
```css
@media (max-width: 640px) {
  .photo-masonry-grid {
    grid-template-columns: repeat(2, 1fr);
    grid-auto-rows: 175px; /* Increased from 140px to accommodate title + badge */
    gap: 0.8rem;
  }
  .photo-card-overlay {
    transform: translateY(0);
    padding: 0.8rem;
    background: linear-gradient(to top, rgba(0,0,0,0.92) 0%, rgba(0,0,0,0.6) 55%, transparent 100%);
  }
  .photo-card-overlay h4 {
    font-size: 0.85rem;
  }
}
```

### 3. Home Bento Hero Card & Shorts Modal (`Home.css`)
```css
@media (max-width: 600px) {
  .bento-flip-card.bento-hero {
    grid-column: span 1;
    min-height: 520px;
    height: auto;
  }
  .bento-flip-card.bento-hero .bento-flip-front {
    flex-direction: column;
    text-align: center;
    padding: 28px 22px 24px 22px;
  }
  .bento-flip-card.bento-hero .bento-flip-hint {
    position: relative;
    bottom: auto;
    left: auto;
    transform: none;
    margin-top: 20px;
    width: 100%;
    text-align: center;
  }
  .video-modal-box {
    max-height: 90vh;
    overflow-y: auto;
    margin: 12px;
  }
}
```

### 4. Floating Enquiry Modal Centering (`FloatingEnquiry.css`)
```css
@media (max-width: 640px) {
  .floating-panel {
    top: 50%;
    left: 50%;
    right: auto;
    bottom: auto;
    transform: translate(-50%, -50%) scale(0.95);
    width: min(360px, calc(100% - 32px));
    max-height: 85vh;
    overflow-y: auto;
  }
  .floating-panel.open {
    transform: translate(-50%, -50%) scale(1);
  }
}
```

### 5. Statutory Committee Table Scrolling (`Committees.css`)
```css
.committee-card-body {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}
.committee-table {
  min-width: 480px;
}
@media (max-width: 640px) {
  .committee-table th,
  .committee-table td {
    font-size: 0.82rem;
    padding: 8px 10px;
  }
}
```

### 6. Blog Design Token Compliance (`Blog.css`)
```css
.blog-filter-btn {
  border-radius: 6px; /* Replaced pill 25px */
}
.blog-category-tag {
  border-radius: 6px; /* Replaced pill 20px */
}
```

## 6. CSS Migration Instructions for WordPress

1. **For Elementor Pro:**
   - Copy `ahws-elementor.css` from `02_WORDPRESS_DEVELOPER_PACKAGE/CSS_STYLESHEETS/` into **Elementor > Site Settings > Custom CSS**.
2. **For Global Theme Styles:**
   - Copy `ahws-standard.css` into **Appearance > Customize > Additional CSS**.
3. **Typography:**
   - Set Font Family to `Montserrat` across Body and Headings.
4. **Button Widget Settings:**
   - Set Border Radius to `6px` globally in Elementor Default Button Styles.
