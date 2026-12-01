# computerphysicslab.github.io

Landing page for the user GitHub Pages site: <https://computerphysicslab.github.io/>.

GitHub serves a user site from the root of the `main` branch in the repository named exactly
`computerphysicslab.github.io`. `index.html` is the homepage; a `README.md` by itself is not
served as a Pages homepage.

There are two static pages that must be kept in sync: `index.html` (English, `/`) and
`es/index.html` (Spanish, `/es/`). Both carry the same content, with translated text and relative
asset paths (`../assets/...`, `../favicon...` on the Spanish page). Each head has `hreflang`
alternates and its own canonical and `og:url`; the `nav.lang` link switches between them without
JavaScript. Update both files when a project or the profile changes.

Edit the two `<ul class="cards">` lists (live demos first, code second). Each entry is a single
`<a class="card">` that wraps the thumbnail and the text and has a short `aria-label`, so the image
is clickable and the card has one accessible name. Each entry has an original SVG thumbnail in
`assets/`; new thumbnails should keep the 480x300 viewBox and the same dark visual style. Keep the
first thumbnail `loading="eager" fetchpriority="high"` (it is the largest contentful paint) and the
rest `loading="lazy"`. The `<ul class="plain">` list under "More code" links to other public
repositories, including the archived Ethereum experiment; it needs no thumbnail. "About and
contact" links only to GitHub and LinkedIn — do not add a cleartext email address.

The head carries per-scheme `theme-color`, favicons (`favicon.svg`, `favicon-32.png`,
`favicon-180.png`), Open Graph/Twitter metadata pointing at `assets/og-preview.png` (1200x630,
generated locally with Pillow) and a JSON-LD `Person` block with GitHub and LinkedIn as `sameAs`.
If the name, description or site URL changes, update every occurrence in both pages. The palette
follows `prefers-color-scheme` (dark by default, light variant) and cards stay compact at 390 px.
Both pages start with a keyboard-only skip link to `#main`. `robots.txt` and `sitemap.xml` list
the two localised URLs; update `lastmod` when either page changes. There is no executable
JavaScript, Jekyll, build step, secrets or external assets; `.nojekyll` keeps the static files
untouched. Both pages end with a dated `<h2>Latest updates</h2>` section (`<ul class="updates">`)
listing recent changes with `<time>` dates; keep the same entries on both pages and add a new one
at the top when the site changes. Then commit and push to `main`.

Pages source: **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)**.

The documentation in this repository is licensed under CC BY-SA 4.0; see `LICENSE-DOCS.md`.
