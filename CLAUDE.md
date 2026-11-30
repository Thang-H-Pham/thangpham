# CLAUDE.md

Guidance for Claude Code (and other contributors) working in this repository.

Personal portfolio site for **Thang Pham**, built with plain static HTML, CSS and JavaScript. There is no framework, no build step, no `package.json` and no test suite.

- Hosting: **GitHub Pages** from the `main` branch, so pushing to `main` deploys the live site.

## Workflow

- **Preview before deploying.** Serve the site locally, review it, and only push to `main` once the change is approved:
  ```bash
  python -m http.server 8000
  ```
- Keep `.idea/` and other local or IDE files out of commits.
- Page content follows the latest resume (`My_Resume.pdf`). When updating content, keep the wording consistent across pages.

## File layout

```
index.html      Home: hero (intro, internship/co-op line, buttons, hero photo)
about.html      Bio, Education, Technical Skills grid, Certifications grid
work.html       Projects (project-card) + Experience (exp-card)
contact.html    Contact info + EmailJS contact form
My_Resume.pdf   Linked from about.html ("View My Resume")
style/
  general.css   Shared by every page: :root tokens, reset, layout, navbar, buttons, glow, footer
  home.css      index.html only
  about.css     about.html only
  work.css      work.html only
  contact.css   contact.html only
js/
  nav.js        Hamburger menu: toggle, close on link click, close on Escape
  year.js       Fills <span id="year"> in the footer
  contact.js    Form validation + EmailJS send (contact page only)
img/
  Photos, project images, hybrid-file-sharing.svg (project diagram)
  skills/          Skill icons that FontAwesome lacks
  Certifications/  Certificate screenshots
```

## Shared page structure

All four pages use the same skeleton. **If you change the header, footer or `<head>`, change all four pages.**

- `<head>`:
  - an inline `document.documentElement.classList.add('js')` script, so the CSS only turns on the hamburger menu when JS runs
  - the FontAwesome kit and the Google Font **Lexend**
  - `general.css`, then the page's own stylesheet
- Header: `.navbar > .navbar-inner.container` holds the `.brand` link, the `.nav-toggle` button (3 spans) and `nav#site-nav.nav-links`. The current page's link has `aria-current="page"`.
- `<main>` (`class="container"` on the inner pages) starts with `.page-header` (an `h1` with `<span class="gold">`, then `.underline` and an intro `p`). Each section is a `.section` with a `.section-header` (`h2` + `.underline`).
- Footer: `Copyright © <span id="year"></span> Thang Pham. All Rights Reserved.`
- Scripts at the end of `<body>`: `year.js`, `nav.js` (+ `contact.js` on the contact page).

## Design system (`style/general.css`)

- Mobile-first. Breakpoints are `min-width: 640px` and `min-width: 960px`. Below 960px the nav becomes a hamburger menu.
- Tokens:

  | Token | Purpose |
  |---|---|
  | `--navy-dark` | Header and footer |
  | `--navy` | Page background |
  | `--gold` | Accent |
  | `--gold-soft` / `--gold-line` | Accent tint and outline |
  | `--text` / `--text-muted` | Text |
  | `--card-bg` / `--card-border` | Cards |
  | `--gutter` | Page side padding |
  | `--section-space` | Space between sections |
  | `--radius` | Corner radius |

- Use the tokens, not hard-coded colors.
- `.container` has a max width of 1200px with gutter padding.
- Buttons: `.btn` (outline pill), `.btn-primary` (filled), `.btn-small`, grouped in `.btn-row`.
- `.gold` / `.highlight` make text the accent color. `.glow` adds the pulsing glow on photos and is turned off under `prefers-reduced-motion`.
- Dark theme only.

## Page components

- **about.html**
  - Bio: `.bio` holds `.bio-photo` and `.bio-text` (`.name`, `.role`, `.bio-divider`).
  - Education: `.edu-card` with `.edu-top`, `.edu-degree`, `.edu-meta`, `.edu-line` and `.edu-courses`.
  - Skills: `.skills-grid > .skill-box`. Each box has an `h3` and `.skill-items > .skill-item`. An item is a FontAwesome `<i>` or an `<img src="./img/skills/...">` with `alt=""`, plus a `<p>` label. The groups are Languages, Web Development, Core Competencies, and Tools & Technologies.
  - Certifications: `.cert-grid > .cert-card` (a linked image + `p`).
- **work.html**
  - `.card-grid` holds the `.project-card`s.
  - Each card has `.project-img` and `.project-body`. The body holds `.project-top` (`h3` + `.project-date`), `.project-stack`, one `.project-desc` per bullet, `.tags > span`, and a GitHub `.btn.btn-small`.
  - Image modifiers: `.project-img--dark` for full-bleed dark illustrations, and `.project-img--icon` (with an optional `.project-img-note`) for projects without a screenshot yet.
  - Experience uses `.exp-card`, with `.exp-top` (`h3` + `.exp-badge`), `.exp-company`, `.exp-location`, `.exp-desc`, `ul.exp-list` and `.tags`. A lone card in a grid spans the full row.
  - If you replace an image but keep its filename, bust the browser cache with a query string, e.g. `image.png?v=2`.
- **contact.html**
  - `.contact-content` holds `.contact-left` (`.contact-info > .contact-item`) and `.contact-right`.
  - The form uses `.form-group`s with inputs `#name`, `#email`, `#subject` and `#message`, error spans `#<field>-error`, and the `#sendBtn` button.

## Contact form (`js/contact.js`)

- It uses the EmailJS browser SDK (`@emailjs/browser@4` from jsDelivr). The EmailJS public key is meant to live in client code.
- Template params are `name`, `email`, `subject`, `messages` (plural, which the template expects) and `time`.
- Validation adds `.show` to `.error` spans and `.input-error` to fields. The button shows sending, sent and failed states, then resets after 3 seconds.

## Verifying changes

There are no automated tests. Serve the site locally and check every page at phone (360px), tablet (~768px) and desktop (≥1280px) widths:

- nothing scrolls horizontally
- the hamburger menu works below 960px
- the browser console shows no errors
