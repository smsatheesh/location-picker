## PlacePicker (location-picker)

A small single-page React app (Vite) for creating a personal collection of places you want to visit. The app sorts available places by distance from the user's current location and lets users pick and persist their selections in session storage.

### Quick checklist
- Features & scope — Done
- Technical functionality & how it works — Done
- Local setup & run instructions (macOS / zsh) — Done

## Features and scope

- Two main lists: "I'd like to visit ..." (your selected places) and "Available Places" (all places).
- Available places are sorted by distance from the user's geolocation.
- Select a place to add it to your collection.
- Remove a selected place with a modal confirmation.
- User selections are persisted in `sessionStorage` for the browser session.
- No backend — static app built with Vite and React, assets are bundled locally.

This project is intended as a small demo / UI exercise rather than a production travel service.

## Technical overview

- Framework: React 19 (functional components, hooks)
- Build tool: Vite
- Language: JavaScript modules (ESM)
- Styling: plain CSS (`src/index.css`)
- State and persistence:
  - In-memory UI state via `useState`/`useRef`/`useEffect`.
  - Persistence across page reloads (same tab/session) using `sessionStorage` keys: `selectedPlaces` (array of place ids).
- Geolocation: browser `navigator.geolocation.getCurrentPosition` is used to obtain latitude/longitude. The app sorts the `AVAILABLE_PLACES` by great-circle distance.
- Distance calculation: `src/loc.js` implements the haversine formula (converted to radians) and `sortPlacesByDistance(places, lat, lon)`.
- Components: see `src/components/` for a small modular decomposition (Places list, Modal, DeleteConfirmation, ProgressBar).
- Assets: Images live in `src/assets/` and are imported in `src/data.js` where each place has `id`, `title`, `image`, `lat`, `lon`.

Files of interest:

- `src/App.jsx` — main app: loads sorted places, manages selected places and modal state.
- `src/data.js` — place definitions and image imports.
- `src/loc.js` — distance calculation and sort helper.
- `src/components/*` — presentational and UI components.
- `package.json` — scripts: `dev`, `build`, `preview`, `lint`.

Contract (inputs / outputs / data shapes):

- Input: browser (desktop/mobile) with JavaScript and Geolocation API support.
- Data shape: a place object { id: string, title: string, image: { src, alt }, lat: number, lon: number }.
- Output: rendered lists ordered by proximity; sessionStorage updated with array of picked place ids.

Edge cases & behaviour

- If the user denies or the browser lacks geolocation, `Available Places` will remain empty until a location is provided (open the app in a browser that supports geolocation or allow permission). Use browser devtools to emulate a geolocation if required.
- Duplicate selections are prevented (the same place id will not be added twice).
- Session-only persistence: closing the tab clears selections; to persist longer, change `sessionStorage` to `localStorage` in `src/App.jsx`.

## Local setup (macOS / zsh)

Requirements:

- Node.js (recommended >=16 LTS, though Vite works on modern Node 16+/18+)
- npm (bundled with Node) or use yarn/pnpm if you prefer.

Commands (run from the repository root):

```bash
# install dependencies
npm install

# start development server (Vite)
npm run dev

# build production bundle
npm run build

# serve the production build locally
npm run preview

# run linter (if configured)
npm run lint
```

Open the dev server URL shown in the terminal (usually `http://localhost:5173`) in a browser. Allow location access when the browser prompts.

Notes and troubleshooting

- Geolocation permission: The app requests the browser location on load (see `src/App.jsx`). If permission is denied, open the site again and grant permission, or emulate a location in browser devtools (Chrome: Sensors → Geolocation).
- Clear selected places: open the browser console and run

```js
sessionStorage.removeItem('selectedPlaces')
```

- To switch from session-based persistence to persistent storage across browser sessions, replace `sessionStorage` calls in `src/App.jsx` with `localStorage`.

Developer notes / next steps (suggested improvements)

- Add graceful fallback UI and message when geolocation is unavailable or denied.
- Add unit tests for `src/loc.js` (distance calc) and components.
- Add TypeScript types for clearer contracts.
- Add CI (lint/build) and a GitHub Pages or Netlify deploy pipeline for a hosted demo.

License: pick a license for the repo (MIT is common for demos).

If you want, I can also add a short CONTRIBUTING.md, tests for `loc.js`, or switch persistence to `localStorage` — tell me which next step you'd like.
