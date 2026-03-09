# SKILL.md
### BAIS 3300 – Module 8 | Personal Landing Page Project

*This file contains the standing instructions for this project. Every time you
begin a coding session, ask Claude to read this file before writing any code.
Claude will follow these standards automatically without you needing to repeat
them in every prompt.*

*To start a session, paste this into Claude:*
*"Please read my SKILL.md file before we begin. I will be asking you to build
and modify my personal landing page."*

---

## 1. Project Overview

This is a personal professional landing page for Jordan Mercer, a senior
Business Analytics student at the University of Iowa, Tippie College of
Business, graduating in May 2026 with a Data Visualization concentration.
Jordan has professional experience as a Data Analytics Intern at MedTrack
Solutions and volunteers as a data coach for the Iowa Food Bank Network.
The site targets recruiters and hiring managers at mid-size healthcare
technology and financial services firms in the Midwest who are hiring for
entry-level business analyst and associate product manager roles. A
successful outcome is a deployed, publicly accessible page that confirms
Jordan's technical skills, highlights her real-world project impact, and
makes it easy for the right people to get in touch — all within 60–90
seconds of landing on the page.

---

## 2. Technical Standards

These rules apply to every file in this project without exception.

**Languages and versions:**
- HTML5 — use semantic elements throughout: `<header>`, `<main>`, `<section>`,
  `<article>`, `<footer>`, `<nav>`
- CSS3 — all styles must be written in `css/stylesheet.css`; no inline `style=""`
  attributes; no `<style>` tags in any HTML file

**Framework:**
- No framework — vanilla CSS only

**Architecture:**
- Static site — no JavaScript, no server-side code, no database, no back-end
- Single `index.html` file in the project root
- External stylesheet: `css/stylesheet.css` in the `css/` folder
- All images stored in the `images/` subfolder and referenced by relative path
  (e.g., `src="images/jordan_mercer_hawkeye.png"`) — never link to external image URLs
- Do not link to or embed the student's resume anywhere on the site

**Responsiveness:**
- Fully responsive at all screen widths from 320px and wider
- No horizontal scrolling on any viewport

**Accessibility — WCAG 2.2 Level AA (non-negotiable):**
- All `<img>` elements must have a descriptive `alt` attribute
- Color contrast ratio: minimum 4.5:1 for normal text, 3:1 for large text
- Heading hierarchy must be logical: `<h1>` → `<h2>` → `<h3>`, no levels skipped
- All link text must be descriptive — no "click here", "read more", or bare URLs
- Page `<title>` element must be descriptive (not "Untitled" or "index")
- All interactive elements (links, buttons) must be keyboard navigable

---

## 3. Design Standards

These visual rules apply to the entire site. Claude must follow them on every
build and every revision.

**Color palette:**

| Role | Hex Code | Usage |
|---|---|---|
| Background | #FFFFFF | Page background |
| Primary text | #334155 | Body copy, paragraphs |
| Heading text | #0F172A | H1, H2 headings |
| Accent | #2563EB | Tagline, links, CTA button, technical skill tags |
| Accent hover | #1D4ED8 | Hover state for accent elements |
| Secondary background | #F8FAFC | Alternate section backgrounds, footer |
| Alternate section bg | #F1F5F9 | Professional skill tags |
| Border | #E2E8F0 | Card borders, nav bottom border, footer top border |
| Muted text | #64748B | Dates, footer text |
| Card title text | #1E293B | H3 card titles, outcome text |
| Tag border | #CBD5E1 | Tool tag borders |
| White | #FFFFFF | Card surfaces, nav background, button text |

**Typography:**
- Heading font: DM Serif Display — import from Google Fonts
- Body font: DM Sans — import from Google Fonts
- Body size: 16px, line height: 1.65
- H1 (Jordan's name): 52px, font-weight 400 (DM Serif Display), dark (#0F172A)
- H2 (section headings): 26px, bold (DM Sans), dark (#0F172A)
- H3 (card titles, subsection labels): 18px, bold (DM Sans), dark (#1E293B)

**Layout:**
- Maximum content width: 820px, centered on the page
- Navigation: sticky top bar with white background, 1px bottom border (#E2E8F0),
  gray text (#475569), anchor links to each section (About, Skills, Experience,
  Projects, Education, Contact); accent color (#2563EB) on hover
- Section spacing: 72px top and bottom padding on each `<section>`

**Component styles:**

*Profile photo:*
- Circular crop, 180px diameter, positioned left in the hero section
- Hero section has a soft gradient background (light blue to light purple) with
  dark text and blue-accented tagline
- 4px white border and subtle shadow on the headshot
- Alt text: "Jordan Mercer, Business Analytics student at the University of Iowa"

*Skill tags:*
- Rounded pill badges (border-radius: 999px), 13px font, padding 4px 14px
- Technical skills: accent color background (#2563EB) with white text
- Professional skills: secondary background (#F1F5F9) with dark text (#334155)
- Tools: white background with a 1px border (#CBD5E1) and dark text (#334155)

*Experience and project cards:*
- White background (#FFFFFF), 1px border (#E2E8F0), border-radius 10px
- Padding 24px, subtle box-shadow on hover (0 4px 12px rgba(0,0,0,0.06))
- Each experience card shows: company name and role (H3), date range, 2–3
  bullet points of impact, and tools used as skill tags
- Each project card shows: project title (H3), tools used as skill tags,
  2-sentence description, outcome, and a GitHub link where available

*Contact links:*
- Display as labeled icon-text badges opening in a new tab (`target="_blank"`
  with `rel="noopener noreferrer"`)
- Include: Email Jordan, Connect on LinkedIn, View on GitHub
- Accent color border and text (#2563EB), white background, rounded corners

*Navigation links:*
- Plain text, gray (#475569) by default, accent color (#2563EB) on hover
- No underline by default; underline on focus for keyboard accessibility

**Tone:**
- Professional but human. Data-driven without being cold.
- Not a creative portfolio, not a corporate brochure.
- Copy should be first-person, direct, and specific. No buzzwords.
- The volunteer work at Iowa Food Bank Network should feel meaningful, not like
  resume padding.

**Reference sites:**
- read.cv — for overall whitespace, simplicity, and typographic restraint
- linear.app/readme — for clean section hierarchy and card-based content layout
