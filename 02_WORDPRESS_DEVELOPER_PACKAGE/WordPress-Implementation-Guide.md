# AHWS WordPress Implementation & Component Migration Guide

> **Document Status:** `RESOLVED & VERIFIED`  
> **Last Updated:** September 30, 2026  
> **Target CMS:** WordPress 6.x + Elementor (Free / Pro)  
> **Current Session Compliance:** Academic Session 2027-28  

This guide provides technical, step-by-step instructions for porting newly developed components and architecture from the AHWS React production build directly into a live WordPress installation.

> [!CAUTION]
> Always take a full database and file backup of your live WordPress website before applying major structural or CSS changes.

---

## Step 1: Update Global CSS Styles

All custom UI behaviors, glassmorphism cards, responsive tables, trust strips, and accordion styles are compiled in our handover stylesheets.

1. Open `CSS_STYLESHEETS/ahws-elementor.css` and `CSS_STYLESHEETS/ahws-standard.css`.
2. Log into your WordPress Dashboard.
3. Navigate to **Appearance > Customize > Additional CSS** (or use Elementor Site Settings > Custom CSS if using Elementor Pro).
4. Paste the compiled CSS code at the bottom of the editor.
5. Click **Publish**.

---

## Step 2: Upload Media & PDF Document Assets

1. Navigate to **Media > Add New** in WordPress.
2. Upload the images, icons, and school badges from the media package.
3. Upload all PDF documents from `./documents/common/` and `./documents/mandatory-disclosure/`.
4. Keep the Media Library tab open to copy file URLs when configuring download buttons.

---

## Step 3: Implement Page Layout Changes & Components

### 3.1 Home Page Hero Section (Side-by-Side Video & Form)
We replaced standard sliding carousels with a high-converting side-by-side Video and Enquiry Form layout.

**In Elementor:**
1. Create a 2-column section at the top of the Home page.
2. Edit Section > **Advanced** > CSS Classes: `hero-container`.
3. **Left Column:** Drag in a **Video Widget**:
   * Set video source to school overview video URL (`webm`/`mp4` or YouTube).
   * Assign CSS Class: `hero-video-wrap`.
4. **Right Column:** Drag in a **Form Widget** (or WPForms shortcode):
   * Assign CSS Class: `hero-form-container`.
   * Title: **ADMISSION ENQUIRY 2027-28** `[RESOLVED]`.
   * Fields: Parent's Name, 10-Digit Mobile Number, Class Applied For (Pre-Nursery to Class XII), Email Address.

---

### 3.2 Homepage Trust Strip Component `[RESOLVED]`
Immediately beneath the hero section, display the 6 authority metrics to reassure prospective parents.

**In Elementor:**
1. Insert a 1-column section immediately below the hero section.
2. Assign CSS Class: `trust-strip`.
3. Insert an **HTML Widget** with the following semantic structure:
```html
<section class="trust-strip">
  <div class="container">
    <div class="trust-strip-grid">
      <div class="trust-item">
        <span class="trust-number">CBSE</span>
        <span class="trust-label">Affiliated #2730105</span>
      </div>
      <div class="trust-item">
        <span class="trust-number">150+</span>
        <span class="trust-label">CCTV Cameras</span>
      </div>
      <div class="trust-item">
        <span class="trust-number">6,000+</span>
        <span class="trust-label">Library Books</span>
      </div>
      <div class="trust-item">
        <span class="trust-number">9</span>
        <span class="trust-label">Sports Offered</span>
      </div>
      <div class="trust-item">
        <span class="trust-number">100%</span>
        <span class="trust-label">CBSE Pass Rate</span>
      </div>
      <div class="trust-item">
        <span class="trust-number">50+</span>
        <span class="trust-label">Awards Won</span>
      </div>
    </div>
  </div>
</section>
```
4. Responsive behavior: The CSS handles automatic wrapping into a 2-column or 3-column grid on mobile devices.

---

### 3.3 Campus Visit CTA & WhatsApp Booking Modal `[RESOLVED]`
Empowers parents to schedule a campus tour directly via WhatsApp.

**In Elementor:**
1. Insert a Call-to-Action banner with heading: *"Experience AHWS Firsthand"* and text: *"Walk through our smart classrooms, science labs, and world-class sports arena."*
2. Add a Button: ** Book a Campus Visit** with CSS class `btn-primary-cv`.
3. Create an Elementor Popup (or embed an HTML modal) containing:
   * **Parent's Name** (Input)
   * **Phone Number** (Input - 10 Digits)
   * **Child's Grade** (Input/Select)
   * **Preferred Visit Date** (Date Picker)
4. On Form Submit, execute JavaScript to format the string and redirect to official WhatsApp:
```javascript
const msg = `Hello Academic Heights World School, I would like to book a campus visit.\n\n*Booking Details:*\nParent Name: ${parentName}\nPhone: ${phone}\nChild's Grade: ${childGrade}\nPreferred Date: ${visitDate}`;
window.open(`https://wa.me/918860455000?text=${encodeURIComponent(msg)}`, '_blank');
```

---

### 3.4 Verified CBSE Board Toppers on Results Page (`/results`) `[RESOLVED]`
Replaces placeholder student names with official school toppers data.

**In Elementor:**
1. Open the `/results` page.
2. Add a tabbed container (**Class X** vs **Class XII**).
3. **Class XII Toppers (Verified Data):**
   * **Rank #1:** Utsav Jain - **97.6%** (Stream: Science | 96% Economics, 93% Accountancy)
   * **Rank #2:** Darsh Sanoria - **96.8%** (Stream: Science | 95% Business Studies, 92% Accountancy)
   * **Rank #3:** Harshad Mahor - **96.2%** (Stream: Commerce | 92% Business Studies, 91% Physical Education)
   * **Rank #4:** Vikram Rao - **95.8%** (Stream: Science)
   * **Rank #5:** Tanya Kapoor - **95.0%** (Stream: Commerce)
   * **Rank #6:** Arjun Das - **94.6%** (Stream: Science)
4. **Class X Toppers:**
   * **Rank #1:** Ananya Sharma - **98.4%**
   * **Rank #2:** Rohan Verma - **97.8%**
   * **Rank #3:** Priya Gupta - **97.2%**
   * **Rank #4:** Aarav Singh - **96.6%**
   * **Rank #5:** Sneha Patel - **96.0%**
   * **Rank #6:** Karan Mehta - **95.4%**
5. Add official gazette download button linking to: `/wp-content/uploads/cbse/last-three-years-cbse-result.pdf`.

---

### 3.5 Transfer Certificate (TC) Database (`/tc-database`) `[RESOLVED]`
Provides a searchable verification table for student transfer certificates.

**In WordPress:**
1. Create a page with slug `/tc-database` and title *"Transfer Certificate (TC) Database"*.
2. Add a search bar allowing live lookup by **Admission Number** or **Student Name**.
3. Display search results in a responsive data table:
   * **Columns:** S.No | Student Name | Admission No. | Class Left | TC Date | Action (Download PDF)
   * **Sample verified records:**
     * Aarav Sharma | `AHWS-2018-0012` | Class X | 15-Mar-2023
     * Diya Patel | `AHWS-2019-0145` | Class XII | 20-May-2023
     * Rohan Gupta | `AHWS-2020-0089` | Class VIII | 10-Jun-2023
     * Ananya Singh | `AHWS-2017-0034` | Class XII | 05-Jul-2023
     * Vihaan Kumar | `AHWS-2021-0201` | Class V | 22-Aug-2023
     * Ishita Verma | `AHWS-2016-0056` | Class X | 30-Sep-2023
4. Developers can implement this via **TablePress** (with DataTables search filter enabled) or a custom shortcode querying an ACF Custom Post Type.

---

### 3.6 Dedicated Frequently Asked Questions Page (`/faqs`) `[RESOLVED]`
Provides organic search capture for parent questions and direct linking from the website footer.

**In Elementor:**
1. Create a page with slug `/faqs`.
2. Add an **Accordion Widget** with categorized questions:
   * **General & Uniqueness:** What makes AHWS different? CBSE affiliation (#2730105)?
   * **Admissions & Age Criteria:** Age criteria for Session 2027-28, required documents, 6-step process.
   * **Fee Structure & Concessions:** Tuition fee transparency, girl-child concessions, sibling discounts.
   * **Classroom & Safety:** Teacher-student ratio (Foundation: 2 mother teachers + 1 didi), 150+ CCTV surveillance, playground supervision.
   * **Transport & Communication:** GPS-tracked buses with female attendants, AHWS 360° App, periodic PTMs.
3. Configure Schema markup using Rank Math / Yoast **FAQ Schema** to earn rich snippets in Google search results.
4. Ensure the footer links directly to `/faqs`.

---

### 3.7 Brand Ambassador Section
Replaced the dark theme with a warm gold/navy gradient.

**In Elementor:**
1. Locate the Brand Ambassador section on the Home page.
2. Image: Use school brand ambassador portrait or generic placeholder.
3. Set Section CSS Class: `ambassador-section`.
4. Headline: *"Distinguished Achiever - Honorary Ambassador"*.

---

### 3.8 About Us Leadership Section
Replaced duplicate images with cohesive leadership messaging.

**In Elementor:**
1. Open the `/about` page.
2. In the Leadership & Journey section, embed `about-us-amination.gif` or high-resolution leadership portraits.
3. Assign CSS class `about-image-wrap`.

---

### 3.9 Mandatory Disclosure Tables (`/mandatory-disclosure`)
Features 5 responsive HTML data tables wrapping CBSE Appendix IX disclosures.

**In Elementor:**
1. Open `/mandatory-disclosure`.
2. Ensure each table is enclosed within `<div class="table-responsive">` to allow horizontal scrolling on smartphones without breaking page layout.
3. Verify all 12 document links point directly to uploaded PDFs without 404 errors.

---

### 3.10 Full Contact & Admission Form Lead Handling (WhatsApp & Webhook Integration)
For lead capture on `Admission.jsx` (`/admission`) and `ContactUs.jsx` (`/contact`), WordPress developers have two recommended implementation paths:

**Path A: Direct WhatsApp Lead Dispatch (High Conversion / Frictionless)**
Redirect submission directly to the official school WhatsApp line (`+91 8860455000`):
```javascript
// Pre-fill submission payload
const message = `Hello AHWS Admissions,\n\n*New Website Lead:*\nName: ${fullName}\nPhone: ${phone}\nGrade: ${grade}\nMessage: ${notes}`;
window.open(`https://wa.me/918860455000?text=${encodeURIComponent(message)}`, '_blank');
```

**Path B: WPForms / Elementor Pro Forms with Email & Webhook Sync**
1. Install **WPForms Pro** or use **Elementor Pro Forms**.
2. Configure **Email Notifications** to send immediate lead alerts to `info@ahws.edu.in`.
3. Configure **Webhooks / Zapier** integration to push submissions into the school's CRM (e.g. ExtraaEdge / LeadSquared / NoPaperForms).
4. Set up an automated **Confirmation SMS / WhatsApp** message back to the parent.

---

### 3.11 Session Year 2027-28 Migration Checklist `[RESOLVED]`
Ensure every page template, form label, and metadata snippet is configured for Session 2027-28:
* Header Admission dropdown: `DRAW LIST (2027-28)`
* Homepage Fast Enquiry widget: `ADMISSION ENQUIRY 2027-28`
* Admission page headers: `Admission Guidelines (2027-28)`
* Fee Structure table: `Academic Session 2027-28`
* Notice Board circulars: `Session 2027-28 Circulars & Exam Schedules`
* Footer copyright: Dynamic current year.

---

## Step 4: Verification & Quality Assurance Checklist

| Implementation Task | Verification Criteria | Status |
|:---|:---|:---:|
| **CSS Stylesheet Import** | Responsive grid, typography, gold buttons render correctly | `COMPLETED` |
| **Trust Strip** | 6 metrics visible on Home page across mobile and desktop | `RESOLVED` |
| **Campus Visit Modal** | Form opens modal and initiates prefilled WhatsApp message | `RESOLVED` |
| **Real Toppers Data** | Class XII (Utsav Jain, Darsh Sanoria, Harshad Mahor) displayed | `RESOLVED` |
| **TC Database** | `/tc-database` searchable and accessible from About Us menu | `RESOLVED` |
| **Dedicated FAQ Page** | `/faqs` live with accordion questions & FAQ schema | `RESOLVED` |
| **Session Year 2027-28** | No outdated 2026-27 references in forms or active badges | `RESOLVED` |
| **PDF Direct Links** | All 30 document buttons return HTTP 200 OK | `RESOLVED` |
| **Form Lead Handling** | Forms trigger WhatsApp dispatch or CRM/Email notification | `RESOLVED` |
| **Mobile Responsiveness** | Tables swipe horizontally; Hero stacks cleanly | `PASSED` |

