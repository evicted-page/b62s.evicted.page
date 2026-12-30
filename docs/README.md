# b62s

One page that names base 62 with the alphabet `0-9A-Za-z`: **b62s**, for base62sortable.

## Files

| File | Purpose |
|---|---|
| `public/index.html` | the page, styles inline |
| `public/fredoka.woff2` | Fredoka variable font (weights 300 to 700), served from here so no font host is contacted |
| `public/monostain.woff2` | Monostain Bold, for the code text |
| `public/_headers` | response headers for Cloudflare Pages |
| `public/robots.txt`, `public/sitemap.xml` | let every crawler in and list the one page |
| `public/404.html` | unknown paths answer 404; without it Cloudflare Pages serves the page for every path |
| `docs/fredoka-OFL.txt`, `docs/monostain-OFL.txt` | the fonts' licenses |

## Deploy

Cloudflare Pages project `b62s-evicted-page`, connected to this repository. No build command, output directory `public`. Every push to `main` deploys.

Visits are counted by GoatCounter (`b62s.goatcounter.com`) and by c at `c.b62s.evicted.page`, which also counts readers whose adblocker stops GoatCounter.
