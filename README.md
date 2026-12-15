# evenstarnav.com

Static landing page for Evenstar Navigation. No build step, no dependencies.

    index.html    home
    about.html    redirect stub: /about -> /#team (About was merged into home)
    style.css     all styles
    img/          images
    _headers      security + cache headers -- INERT on GitHub Pages (this is a
                  Cloudflare/Netlify convention). Left in place in case this ever
                  sits behind Cloudflare's proxy later; does nothing today.

## Editing

Open the HTML, change the text, commit, push. GitHub Pages redeploys on push to `main`
(usually live within a minute or two -- check the Actions tab for build status).

To preview locally:

    python3 -m http.server 8777    # then open http://localhost:8777

## Notes

- Brand: Night palette with cool silver, Cinzel headings, Inter body (Google Fonts).
  Source kit: "Evenstar brand for the team" (logo files, brand guide, website mockups).
  Don't stretch, recolour or redraw the star; the header/footer use the supplied
  outline lockup (`img/lockup.webp`), so the wordmark is never retyped.
- `img/star*.webp`, `lockup.webp`, `favicon.png`, `apple-touch-icon.png` and `og.jpg`
  are resized from the kit's PNGs. `terrain.svg` is a generated stand-in for the
  kit's terrain-line pattern (the pattern file wasn't in the kit); swap in the
  official SVG when we have it.
- The team lives on the home page (`#team`). `about.html` only redirects there, so the
  old `/about` URL from the Wix era keeps working; don't delete it.

See `DEPLOY.md` for the cutover from Wix.
