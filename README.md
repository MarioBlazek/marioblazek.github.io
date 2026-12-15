# marioblazek.dev

Personal website of Mario Blažek, served by GitHub Pages at <https://marioblazek.dev/>.

## Structure

- `index.html`: the whole site, one page.
- `assets/css/site.css`: styles, including dark mode.
- `assets/images/`: favicons.
- `CNAME`: custom domain for GitHub Pages.
- `.nojekyll`: serve files as they are, without a Jekyll build.

## Local preview

No build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Deploy

Push to `master`. GitHub Pages publishes the branch root.
