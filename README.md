# Shaza Gouda, portfolio

Static site built with plain HTML, CSS, and vanilla JavaScript. No build step, no dependencies.

## Structure

```
index.html
style.css
script.js
README.md
assets/
  profile.jpg
  Shaza_CV.pdf
  favicon.svg
  projects/        <- project screenshots go here
```

## Project screenshots

Each project card has a gradient placeholder. To use a real screenshot:

1. Export the image as `.webp` (about 1200 px wide, under 150 KB) and save it in `assets/projects/` with the name below.
2. In `index.html`, find the card and remove the `<!--` and `-->` around its `<img>` line. The placeholder hides itself.

| Project | File | Size |
| --- | --- | --- |
| Terra Twin | `assets/projects/terra-twin.webp` | 1200 x 800 |
| A3DET CODE | `assets/projects/a3det-code.webp` | 1200 x 675 |
| TrustLink | `assets/projects/trustlink.webp` | 1200 x 675 |
| Line-Following & Edge-Detection Robots | `assets/projects/robots.webp` | 1200 x 675 |
| FatoraBee | `assets/projects/fatorabee.webp` | 1200 x 675 |
| STAR Shop | `assets/projects/star-shop.webp` | 1200 x 675 |

Update the `alt` text to describe what the screenshot shows.

## Things to confirm

- The site URL is set to `https://shazagouda.github.io/Shaza-Gouda/` in the canonical link, Open Graph tags, Twitter tags, and JSON-LD. Change it in `index.html` if the final address differs.
- Terra Twin has no tech stack chips, because no stack was provided. Add a chips list to its card once confirmed.

## Deploy to GitHub Pages

1. Put all files in the root of the repository (`Shaza-Gouda`), keeping the `assets/` folder as is.
2. Commit and push to the `main` branch.
3. On GitHub, open **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
5. Wait about a minute. The site appears at `https://shazagouda.github.io/Shaza-Gouda/`.

All paths are relative, so the site also works when opened from a local folder.

## Check after deploying

- Every link opens (live demo, GitHub repos, LinkedIn post, six certificates, CV download, mailto, tel).
- Theme toggle switches and remembers the choice after a reload.
- Mobile menu opens, closes on link click and on Escape.
- Nav highlights the section you are reading.
- No horizontal scroll at 320 px width.
- Lighthouse (mobile and desktop) scores 95 or higher in all four categories.
- Share the link in a chat app to confirm the preview image and title.
