# Jordan Mercer — Personal Landing Page

A single-page personal professional landing page for Jordan Mercer, a senior Business Analytics student at the University of Iowa.

## Project Structure

- `index.html` — Main HTML page with all content sections (Hero, About, Skills, Experience, Projects, Education, Contact)
- `css/stylesheet.css` — All styles (colors, typography, layout, responsive breakpoints)
- `images/jordan_mercer_hawkeye.png` — Headshot/avatar image
- `jordan_mercer_PRD.md` — Product Requirements Document
- `jordan_mercer_STANDARDS.md` — Technical and design standards

## Tech Stack

- Vanilla HTML5 + CSS3, no JavaScript
- Google Fonts: DM Serif Display, DM Sans
- Static site served via Python HTTP server in dev, deployed as static site

## Design

- **Colors:** Background #FFFFFF, text #334155, accent #2563EB, headings #0F172A, secondary bg #F8FAFC
- **Fonts:** DM Serif Display (H1), DM Sans (body, H2, H3)
- **Layout:** Max-width 820px centered, sticky nav, responsive from 320px+

## Running

```
python3 -m http.server 5000 --bind 0.0.0.0
```

## Deployment

Configured as a static site with `publicDir: "."`.
