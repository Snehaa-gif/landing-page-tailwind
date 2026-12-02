# Coachly – Responsive Landing Page

A single-page, fully responsive landing page for an online coaching / courses brand, built with **HTML and Tailwind CSS** from a Figma community design.

**Live demo:** _see the repository description_

## Sections

1. **Navbar** – logo, links, cart / account / search icons, Login and Signup; collapses to a hamburger menu on small screens.
2. **Hero** – headline, call-to-action buttons, course search box, quote card and hero photo.
3. **Logo strip** – companies our learners work at.
4. **Featured Courses** – 3 × 2 grid of course cards (students, duration, price, add-to-cart).
5. **Why learn with our courses?** – Learn / Graduate / Work.
6. **Top Categories** – six category cards.
7. **Subscribe banner** – email form with validation and a friendly message.
8. **Video** – video thumbnail with a play button.
9. **Testimonials** – three student reviews with ratings.
10. **Footer** – address, link columns, social icons and copyright.

## Responsive behaviour

- Mobile first: single column on phones, 2 columns on tablets, full layout from `lg` (1024px).
- Grids adapt: courses 1 → 2 → 3 columns, categories 2 → 3 → 6 columns.
- Decorative shapes and floating avatars are hidden on small screens to keep content readable.
- Tested at 390px (phone) and 1470px (desktop) with no horizontal scrolling.

## Tech

- HTML5 (semantic sections, accessible labels, `aria-*` on interactive icons)
- Tailwind CSS v4 (CLI build) with a small custom theme (`src/input.css`)
- Google Fonts: Fredoka (headings) and Saira (body)
- A few lines of vanilla JavaScript for the mobile menu and subscribe form
- Icons are inline SVG

## Project structure

```
index.html          the page
src/input.css       Tailwind entry + theme (colours, fonts, small components)
dist/output.css     compiled, minified CSS (committed so the page runs without a build)
images/             images exported from the design
```

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

To change styles, rebuild the CSS:

```bash
npm install
npm run dev     # watch mode
npm run build   # minified build
```

## Deploy

The folder is static: drag it into Netlify Drop (or connect the repo with no build command and publish directory `.`).

## Credits

Layout based on the "Landing page 2" Figma community file. Brand name, logo and address are fictional.
