# Dot Motion Studio

An SVG animation playground focused on the irregular timing and held poses of stop motion. Built with native SVG, CSS keyframes, and browser JavaScript; no build step or runtime dependencies.

## Run locally

From this folder, run `python3 -m http.server 4173 --directory dist`, then open http://localhost:4173.

## Working with graphics

Import an SVG to animate your own graphic. The studio opens with a flower graphic in the preview. Each SVG circle, ellipse, path, rectangle, polygon, polyline, or line is one animated piece. To animate every dot independently, export each dot as an individual shape rather than a single compound path. Imported graphics use one selected ink color. Scripts, external content, styles, masks, filters, and unsupported SVG elements are removed during import. Filled dot graphics work best; outline strokes and SVG symbols should be converted to individual filled paths first.

The Color tab includes 20 unique named colors read from the linked Figma page, grouped into Core, Warm, Cool, Additional, Neutrals, and Interface. Exact source values are retained in `dist/palette.json`.

Choose from 12 effects, including Jitter, Rattle, Boil, Shape shift, Ink loop, and Spacing. Frame feel defaults to hard cuts with held poses. Size, spacing, dot shape, colors, intensity, staggering, and loop duration remain adjustable. Sample density changes the number of dots on the starting graphic; imported graphics retain their original shape count.

Exports are self-contained animated SVGs or standalone HTML. Inline embed code contains both SVG geometry and CSS. Transparent export omits a background rectangle. The editor uses JavaScript to prepare geometry and controls; the exported animation runs in CSS without JavaScript. Exports honor the operating system's reduced-motion preference.

The local preview never uploads imported SVGs. Refreshing the page currently resets the session; download an export to retain your result.

## Files

- `dist/index.html`: interface
- `dist/style.css`: responsive layout and appearance
- `dist/app.js`: geometry, SVG import, animation generation, controls, and export
- `.openai/hosting.json`: private Sites hosting identity

## Deploy to GitHub Pages

Every push to `main` publishes the contents of `dist/` automatically through `.github/workflows/deploy-pages.yml`. No build step or separate deployment command is required. Edit the files in `dist/`, commit, and push to `main`.

Live site: https://bavalosfigma.github.io/design.dotanimation/

Check progress in the repository's **Actions** tab under **Deploy studio to GitHub Pages**. To redeploy the current version manually, select that workflow and choose **Run workflow**. Repository **Settings → Pages → Build and deployment → Source** must remain set to **GitHub Actions**.

The workflow checks JavaScript syntax before uploading the site, uses the `github-pages` deployment environment, and receives only the repository and deployment permissions it needs. GitHub provides its deployment credentials automatically; no additional secrets are required.
