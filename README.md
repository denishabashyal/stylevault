# StyleVault (HTML, CSS & JavaScript)

StyleVault is an editorial fashion website for an FSE project, built with **plain HTML, CSS and JavaScript**. There are no frameworks or libraries, and no server or installation is needed.

## How to open it

1. Unzip the folder.
2. Double-click **`index.html`**. It opens in your browser (Chrome, Edge, Firefox or Safari).

That's it. The site works offline because the photos and fonts are included.

## Features

| Feature | Page | What it does |
|---|---|---|
| Homepage | `index.html` | Full-width hero banner, a scrolling rail of style edits, Editor's Picks, a quote band, the newest looks and a community call to action |
| Explore by category | `explore.html?category=Formal` | Casual, Formal, Streetwear, Vintage and Minimalist, plus Festive, Activewear, Preppy and Resort |
| Search & filter | `explore.html` | Results update as you type; filter by category, occasion and garment; sort by featured, newest, most viewed or A to Z. The URL updates, so filtered views can be bookmarked |
| Outfit details | `outfit.html?id=1` | Large photo, description, colour palette, wardrobe pieces, numbered styling notes and related looks |
| My Vault | `vault.html` | Save or remove favourites with the heart button on any card; clear the whole vault |
| Submit Your Style | `submit.html` | Drag and drop a photo with a live preview, category chips, occasion, garment, pieces, tips, a colour palette picker and inline validation |
| Dashboard | `dashboard.html` | Total outfits, community submissions, vault and view counts, category and occasion charts, recently viewed looks and a recent submissions table |

Also included: a mega menu, a full-screen search (press `/`), a mobile drawer menu, hover effects, scroll animations and responsive layouts for desktop, tablet and mobile.

## How data is stored

- The 15 editorial looks are in `assets/js/data.js`.
- My Vault, your submissions and view history are saved in the browser's **localStorage**, so they persist after you close the browser on the same computer and browser.
- Uploaded photos are resized to at most 1000px before saving, so they fit in browser storage. If storage fills up, the form tells you, and you can delete your own submissions from their outfit page.
- Three looks are credited to sample community members as demo data, so the dashboard has content on first open.

## Project structure

```
index.html        Homepage
explore.html      Categories, search, filters
outfit.html       Outfit details (?id=…)
vault.html        My Vault
submit.html       Submit Your Style form
dashboard.html    Dashboard
assets/
├── css/style.css   All styles: palette, typography, layout, hover effects, responsive rules
├── js/data.js      Outfit data
├── js/app.js       Shared header and footer, storage, cards, and the logic for each page
├── images/         Fashion photography (.webp)
└── fonts/          Playfair Display + DM Sans (self-hosted)
```

Each HTML page sets `<body data-page="…">`, and `app.js` runs the matching page function. The shared header and footer are created by JavaScript, so they are written once.

## Design

- **Palette:** black `#111111`, ivory `#fbf8f2`, beige `#efe7da`, champagne gold `#c8a96a`.
- **Type:** Playfair Display for magazine-style headlines, DM Sans for body text.
- **Inspiration:** a Vogue-style serif masthead and numbered features, Zara-style minimal uppercase navigation and image-led grids, and a warm lifestyle mood with a running announcement bar.

## Security note

Everything a user types (titles, names, descriptions) is escaped before it is shown on the page, so typed HTML or scripts are displayed as text and never run.

## Credits

- Photography: original AI-generated editorial images in `assets/images`.
- Typefaces: Playfair Display and DM Sans, under the SIL Open Font License (licence files in `assets/fonts`).
