# Portfolio v1 (light theme)

Personal site of Vivekvardhan Panchala. One static file, `index.html` (HTML + CSS + vanilla JS, no build step). `resume.pdf` is served by the Resume buttons.

## Edit
- Open `index.html` in any editor; double-click it to preview in a browser.
- Project cards come from the `PROJECTS` data near the bottom `<script>` (title, text, flow steps, metrics, links). Experience, About and Contact are plain HTML sections.
- Colours and fonts are CSS variables at the top (`:root` for light, `[data-theme=dark]` for dark).
- To swap the résumé, replace `resume.pdf` with a new file of the same name.

## Deploy
vercel.com > Add New > Project > import this repo > Framework preset **Other** > Deploy. Or GitHub Pages: Settings > Pages > branch `main`.

## AI assistants
Rules for any AI editing this: keep it one static file with no framework; never invent metrics (every number is a real measured result from the projects); no orange or red accents (owner's preference); test at 390 px wide for horizontal scroll.
