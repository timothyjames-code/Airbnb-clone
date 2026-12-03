# Airbnb clone

A learning project: one static page in the style of Airbnb's Experiences section. It is a front-end exercise with hardcoded data. It does not book anything, it does not talk to Airbnb, and this repository has no deployed site.

## Stack

Versions below are the ones `package-lock.json` installs. Ranges live in `package.json`.

- React 18.2.0 and React DOM 18.2.0
- Vite 4.5.0 and `@vitejs/plugin-react` 4.1.1
- ESLint 8.53.0, with `eslint-plugin-react` 7.33.2, `eslint-plugin-react-hooks` 4.6.0, and `eslint-plugin-react-refresh` 0.4.4

Styling is the plain CSS in `src/index.css`. `index.html` sets the title to "Airbnb Clone" and requests Poppins (weights 300 and 600) from Google Fonts.

The UI is JavaScript (`.jsx`). `@types/react` and `@types/react-dom` are devDependencies, and the repo has no TypeScript source. There is no router, no data-fetching library, and no test script.

## What the page shows

`npm run dev` serves a single page:

- A navbar with `images/airbnb-logo.png`
- A hero with `images/photo-grid.png`, the heading "Online Experiences", and the sentence under that heading
- Three cards from the array in `src/data.jsx`

Each card shows its cover photo, star rating, review count, location, title, and price (`From $X / person`). `openSpots === 0` renders a **SOLD OUT** badge. A card that still has spots and whose `location` is `"Online"` renders an **ONLINE** badge. The Norway card has open spots and no badge.

The card row does not wrap (`overflow-x: auto` on `.cards-list`), so a narrow window scrolls the cards sideways. The `description` strings in `src/data.jsx` are not rendered. The cards are not links.

## Run locally

Node.js and npm. The repo does not set an `engines` field.

```bash
npm install
npm run dev
```

Vite prints a local URL, port 5173 unless that port is already taken. The dev server serves the `images/` directory, and the logo, photo grid, stars, and cover photos load there.

Other scripts in `package.json`:

- `npm run build` writes a production bundle to `dist/`
- `npm run preview` serves that bundle (port 4173 by default)
- `npm run lint` runs ESLint on `.js` and `.jsx` files

Image `src` values are plain strings such as `../images/katie-zaferes.png`. Those files are not imported and are not in `public/`, so the production build does not copy `images/` into `dist/`. On `npm run preview` those image requests return 404, and the card layout collapses around the missing photos. The heading, intro sentence, badges, titles, ratings, and prices still render.

`npm run lint` currently exits with 18 errors, all `react/prop-types` on `src/componants/Card.jsx`. The script uses `--max-warnings 0`.

## Hosting

GitHub Pages is not enabled, the repository homepage is empty, and there is no deployment config, release, or screenshot in the repo. View the page with `npm run dev`.
