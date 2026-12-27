# CampusFind – LPU Campus Navigator

INT335 Design Thinking prototype ("Lost on a 600-Acre Campus"). Find. Navigate. Explore LPU.

## Run
Open `index.html` in a browser. No build step or server needed.

## Files
- `index.html` – page shell
- `style.css` – design system (light/dark themes)
- `script.js` – location data (`L` array), search, map, navigation, admin prototype
- `assets/lpu-site-plan.jpg` – LPU site plan used as the map background

## Data rules
Each location: `name, cat, block, description, x, y, facilities, openingHours, verified`.
`x, y` are pixel positions on the site-plan image (map is not to scale). Positions marked
"estimated" are guesses from the legend and must be confirmed. Distances and routes are demo values.
Nothing here is official LPU data until `verified` is confirmed by LPU.

## Known issues to verify
The site plan numbers some blocks differently from LPU's web listings (e.g. Nos. 12, 29, 30, 35, 37, 55).
See the `CF` object in `script.js`.
