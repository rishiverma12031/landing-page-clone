# Landing Page Clone 🌐

A fully static landing page built with HTML and CSS — cloning the structure and feel of a modern SaaS product page. Built to practice precise layout, component design, visual hierarchy, and interactive states without any JavaScript or frameworks.

🔗 **[Live Demo](https://rishiverma12031.github.io/landing-page-clone)**

## What's On The Page

- **Sticky header** — navigation bar that stays fixed at the top on scroll
- **Hero section** — full-viewport background image with gradient overlay, headline, and CTA buttons
- **Features section** — three-column card layout
- **Testimonials section** — quote cards with styled pseudo-element decorations
- **Pricing section** — two-tier pricing cards with a highlighted "Pro" variant
- **CTA section** — full-viewport call-to-action block
- **Contact section** — styled form with validation states
- **Footer** — links and copyright

## Key CSS Concepts Practiced

- **CSS custom properties** — `--primary`, `--text`, `--background` used consistently throughout
- **Modern CSS color functions** — `color-mix(in oklch, ...)` for tinting and transparency
- **Flexbox** — used for layout at every level (header, nav, sections, cards, form, footer)
- **Sticky positioning** — header stays visible on scroll using `position: sticky`
- **Smooth scroll** — `scroll-behavior: smooth` with `scroll-margin-top` on sections to offset the sticky header
- **BEM-like naming** — `card`, `card__image`, `nav__link`, `button--primary` for readable, scalable CSS
- **Button variants** — three button styles (`--primary`, `--secondary`, `--link`) sharing a base class
- **Micro-interactions** — `transform: translateY(-1px)` on hover, `scale(0.98)` on active, with `transition` for smoothness
- **Focus-visible states** — keyboard-accessible focus outlines on all interactive elements
- **Pseudo-elements** — `::before` and `::after` for quotation marks, checkmarks, and name prefixes — no extra HTML
- **Linear gradient overlay** — darkening a background image using `linear-gradient` layered on top
- **Responsive wrapping** — `flex-wrap` on card containers so layout adapts naturally

## Project Structure

```
landing-page-clone/
├── index.html
├── css/
│   └── style.css
├── images/
│   └── hero-image.webp
└── README.md
```

## How to View Locally

No build tools needed — just open `index.html` in your browser.

```bash
git clone https://github.com/rishiverma12031/landing-page-clone.git
cd landing-page-clone
# Open index.html in your browser
```

---

*Part of my self-taught frontend development journey. See more projects at [github.com/rishiverma12031](https://github.com/rishiverma12031)*