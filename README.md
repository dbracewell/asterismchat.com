# asterismchat.com

The Asterism project website: one static page, no build step.

- `index.html`: the whole page, with its CSS and a few lines of JavaScript inline
  (theme toggle, learning-mode tabs, copy button).
- `assets/images/`: screenshots from the Asterism user guide, as WebP at 1600px.
- `assets/fonts/`: Schibsted Grotesk and JetBrains Mono (latin subset), the
  app's fonts, under the SIL Open Font License (`OFL-*.txt`).
- `assets/favicon.svg`, `apple-touch-icon.png`, `og-image.png`: the app's icon
  and its social preview image.

Colors follow the app's bundled themes: Atlas in light mode and Night Atlas in
dark mode. The page follows the system setting until a visitor uses the toggle,
which it remembers in `localStorage`.

To preview it: `python3 -m http.server 8000`, then open http://localhost:8000.
Any static host works (GitHub Pages, Netlify, Cloudflare Pages, S3).

`og:url`, `og:image` and the canonical link use https://asterismchat.com/.
Social previews need that absolute URL, so change them if the domain changes.
