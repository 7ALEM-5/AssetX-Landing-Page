# Worthava — Landing Page

The landing page for **Worthava**, a marketplace in Egypt for surplus and used assets, open to businesses and individuals. Anyone can sell what they no longer need, or buy for less than new.

## Features
- Arabic (default, RTL) and English, with a language toggle
- Light and dark mode (follows the system setting, can be toggled)
- Fully responsive: mobile, tablet, desktop
- Subtle scroll-reveal animations and transitions; respects `prefers-reduced-motion`
- Scroll-driven "under construction" finale: the logo assembles piece by piece
- Contact through WhatsApp (prefilled message), email and Facebook

## Structure
```
index.html        page markup (Arabic source text)
css/styles.css    themes, RTL/LTR layout, responsive rules, motion
js/i18n.js        English translations
js/main.js        language, theme, menu, reveal, tabs, counters
assets/           Worthava logo, icon and favicon
```

## Run locally
Plain HTML/CSS/JS, so there is no build step. Open `index.html` directly, or serve the folder:

```bash
npx serve .
```

## Deploy
Works on any static host. On GitHub Pages: **Settings → Pages → Deploy from branch → `main` / root**.
