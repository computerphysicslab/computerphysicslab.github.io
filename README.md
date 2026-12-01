# computerphysicslab.github.io

Landing page for the user GitHub Pages site: <https://computerphysicslab.github.io/>.

GitHub serves a user site from the root of the `main` branch in the repository named exactly
`computerphysicslab.github.io`. `index.html` is the homepage; a `README.md` by itself is not
served as a Pages homepage.

To add or update a link, edit the two `<ul>` lists in `index.html` (live demos first, code second).
Each entry is a single `<a class="card">` that wraps the thumbnail and the text and has a short
`aria-label`, so the image is clickable and the card has one accessible name. Each entry has an
original SVG thumbnail in `assets/`; new thumbnails should keep the 480x300 viewBox and the same
dark visual style. Keep the first thumbnail `loading="eager" fetchpriority="high"` (it is the
largest contentful paint) and the rest `loading="lazy"`.

The head carries the canonical URL, `theme-color`, favicons (`favicon.svg`, `favicon-32.png`,
`favicon-180.png`), Open Graph/Twitter metadata pointing at `assets/og-preview.png` (1200x630,
generated locally with Pillow) and a JSON-LD `Person` block. If the name, description or site URL
changes, update every occurrence consistently. There is no executable JavaScript, Jekyll, build
step, secrets or external assets; `.nojekyll` keeps the static files untouched. Then commit and
push to `main`.

Pages source: **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)**.

The documentation in this repository is licensed under CC BY-SA 4.0; see `LICENSE-DOCS.md`.
