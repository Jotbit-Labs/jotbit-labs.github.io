# jotbit-labs.github.io

The Jotbit website: https://jotbit-labs.github.io

| Address | What |
|---|---|
| `/` | Home page: the slogan, the board picture, two buttons (try in the browser, download) and the features. Plain HTML and CSS, no scripts. |
| `/board/` | The Jotbit board in your browser (Flutter web build). Your board is saved in your browser. |
| `/download/` | Download page: plain HTML, CSS and a little JavaScript. No build step, no external requests, no cookies or tracking. |
| `/demo/` | Old address of the browser version; forwards to `/board/`. |

## Files

```
index.html                                        home page (uses download/assets/)
board/                                            the browser version (output of the Flutter web build;
                                                  board/index.html also carries the title, description,
                                                  link previews and structured data)
download/index.html                               download page
download/assets/jotbit.css                        styles (light and dark follow the visitor's system)
download/assets/jotbit.js                         download buttons and device detection
download/assets/jotbit-logo.svg                   logo and browser favicon
download/assets/jotbit-favicon-48.png             favicon for search results
download/assets/jotbit-apple-touch-icon.png       home screen icon (180 x 180)
download/assets/jotbit-logo-512.png               logo for search engines
download/assets/jotbit-social-card.png            link preview image (1200 x 630)
demo/index.html                                   forwards old /demo/ links to /board/
404.html                                          page for missing addresses
robots.txt, sitemap.xml                           for search engines
.nojekyll                                         serve files as they are (no Jekyll processing)
```

## Updating the browser version

Build the web app with `--base-href /board/` and replace the `board/` folder with the build output, leaving out
`canvaskit/`, `*.map`, `*.symbols` and `.last_build_id`. Nothing outside `board/` changes. Check that the new
`board/index.html` still has the public head (title, description, canonical, link previews, structured data) and
`<base href="/board/">`.

## Turning on a download

Edit the `DOWNLOADS` block at the top of `download/assets/jotbit.js`: set `available: true` and fill in `url`.
Until then the button shows "Coming soon".

| Platform | URL |
|---|---|
| Mac | `https://github.com/Jotbit-Labs/jotbit-labs.github.io/releases/latest/download/Jotbit.dmg` (a release of this repository with that file) |
| Windows | the download's release URL |
| Android | `https://play.google.com/store/apps/details?id=<application id>` |
| iPhone and iPad | `https://apps.apple.com/app/id<numeric app id>` |

The visitor's device is detected and its card is highlighted.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000 (home), /board/ (the board) and /download/
```

## Publish

Push to the `main` branch of `Jotbit-Labs/jotbit-labs.github.io`. GitHub Pages deploys from branch `main`,
folder `/ (root)`.

## Search engines

1. Google Search Console (https://search.google.com/search-console): the URL-prefix property
   `https://jotbit-labs.github.io/` is verified with the `google….html` file in the repository root
   (keep it there). Submit `sitemap.xml` and use "Request indexing" on `/` and `/download/`.
2. Bing Webmaster Tools (https://www.bing.com/webmasters): import the site from Search Console.
   Bing also feeds DuckDuckGo and Yahoo.
3. When a page changes a lot, update its `<lastmod>` in `sitemap.xml`.

## License

Copyright (c) 2026 Jotbit Labs. Licensed under
[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). See [LICENSE](LICENSE).
