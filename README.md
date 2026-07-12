# CASAAID — China Admission Scholarship Agency Aid

A complete, fully-linked multi-page static website for CASAAID, an educational consultancy that helps international students secure scholarships and placements at top Chinese universities.

---

## 📁 Project Structure

```
casaaid-website/
├── index.html          # Homepage — hero, programs preview, stats, CTA
├── programs.html       # Academic programs — detailed info for all disciplines
├── about.html          # About us — mission, values, timeline, team, FAQ
├── scholarships.html   # Scholarship opportunities — CSC, Provincial, University, BRI
├── contact.html        # Contact page — info, form, office hours
├── apply.html          # Application form — full consultation request
└── README.md           # This file
```

---

## 🚀 Quick Start

1. **Download** the `casaaid-website` folder.
2. **Open** `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge).
3. **Navigate** using the top navigation bar — all links are fully functional.

> No server, build tools, or dependencies required. This is a pure static HTML/CSS website.

---

## 📄 Pages Overview

### 1. `index.html` — Homepage
- Hero section with headline, description, and stats (50+ universities, 2,000+ students, 100% free)
- Grid of 6 featured academic programs with images and descriptions
- Call-to-action section linking to the application form
- Animated card entrance effects

### 2. `programs.html` — Academic Programs
- Detailed program pages for:
  - Medicine (MBBS)
  - Law & Philosophy
  - Chemical Engineering
  - Civil Engineering
  - Computer Science
  - Architecture
- Each program includes image, description, degree info, duration, language, and an apply button
- Additional "Other Available Programs" section (Business, International Relations, Electrical, Mechanical, Pharmacy, Dentistry)

### 3. `about.html` — About Us
- Mission statement and "Why Choose Us" sections
- Core values (Student-First, Transparency, Inclusivity, Excellence)
- Company timeline (2018–2026)
- Team member profiles
- FAQ accordion-style section

### 4. `scholarships.html` — Scholarships
- Detailed cards for 4 major scholarship types:
  - Chinese Government Scholarship (CSC)
  - Provincial Government Scholarships
  - University-Specific Scholarships
  - Belt and Road Initiative Scholarship
- Each includes coverage details, eligibility requirements, and apply buttons
- 6-step application process visualization
- Scholarship comparison table

### 5. `contact.html` — Contact
- Contact information (email, WeChat, WhatsApp, Telegram, address)
- Office hours
- Full contact form (name, email, phone, country, program interest, message)
- Map placeholder section
- Social media links

### 6. `apply.html` — Apply Now
- Multi-step application form covering:
  1. Personal Information
  2. Academic Background
  3. Program Interest
  4. Language Proficiency
  5. Additional Information
- Benefits highlight bar
- Terms and privacy agreement checkbox

---

## 🔗 Navigation Links

All pages share a consistent sticky navigation bar with these links:

| Link | Target Page | Active State |
|------|-------------|--------------|
| **Home** | `index.html` | Highlighted on homepage |
| **Programs** | `programs.html` | Highlighted on programs page |
| **About** | `about.html` | Highlighted on about page |
| **Scholarships** | `scholarships.html` | Highlighted on scholarships page |
| **Contact** | `contact.html` | Highlighted on contact page |
| **Apply Now** | `apply.html` | Button on all pages |

Internal links also connect:
- Program cards on homepage → specific program sections on `programs.html`
- Footer links → respective pages
- CTA buttons → `apply.html`
- Scholarship cards → `apply.html`

---

## 🎨 Design System

| Token | Value | Usage |
|-------|-------|-------|
| `--primary` | `#1e3a5f` | Headings, footer, dark accents |
| `--primary-light` | `#2c5282` | Gradients, hover states |
| `--accent` | `#3b82f6` | Buttons, links, highlights |
| `--accent-hover` | `#2563eb` | Button hover |
| `--text` | `#1f2937` | Body text |
| `--text-light` | `#6b7280` | Secondary text, descriptions |
| `--bg` | `#f8fafc` | Page background |
| `--white` | `#ffffff` | Cards, content areas |

- **Font:** Inter (Google Fonts)
- **Responsive:** Mobile-first with breakpoints at 768px
- **Animations:** Fade-in-up on scroll, hover lift effects on cards

---

## 🖼️ Images

All images are loaded from Unsplash via CDN URLs. An internet connection is required for images to display. If you need to use the site offline, download the images and update the `src` attributes.

---

## ✏️ Customization Guide

### Change Contact Information
Edit these files:
- `contact.html` — email, phone, WeChat, WhatsApp, address
- `about.html` — team member names and roles
- `footer` section in all pages — consistent contact info

### Add a New Program
1. Add a new card to the grid in `index.html`
2. Add a detailed section in `programs.html`
3. Update the footer program links if needed

### Add a New Scholarship
1. Copy an existing scholarship card in `scholarships.html`
2. Update the title, description, coverage, and eligibility
3. Add to the comparison table

### Change Colors
Edit the CSS `:root` variables at the top of the `<style>` block in each HTML file:
```css
:root {
    --primary: #1e3a5f;      /* Change this */
    --accent: #3b82f6;       /* And this */
    /* ... */
}
```

### Add Google Analytics / Tracking
Paste your tracking script inside the `<head>` of each HTML file, just before the closing `</head>` tag.

---

## 📱 Browser Support

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+
- Mobile browsers (iOS Safari, Chrome Mobile)

---

## 📜 License

This website template is created for CASAAID. All rights reserved.

---

## 🆘 Support

For questions or issues with this website template:
- Email: info@casaaid.org
- WeChat: CASAAID
- WhatsApp: +86 XXX XXXX XXXX

---

*Built with HTML5 & CSS3. No frameworks, no dependencies, no build step.*
