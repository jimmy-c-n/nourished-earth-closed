# Nourished Earth - closed notice

Static "closed permanently" page for nourishedearth.com.au, served by GitHub Pages.

- `index.html` - the notice (HTTP 200)
- `404.html` - same notice, served by GitHub Pages for every other URL (HTTP 404)
- `.nojekyll` - skip the Jekyll build

GitHub Pages cannot send custom status codes, so old URLs return 404 rather than 410.
