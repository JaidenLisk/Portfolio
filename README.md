# Jaiden Lisk · Portfolio

Static export of the portfolio designed on Claude Design.

- `public/` is the whole site. `index.html` sends phones to `MobileHome.dc.html` and computers to `Main.dc.html`. Add `?view=desktop` or `?view=mobile` to any page to force a version.
- `wrangler.jsonc` deploys `public/` to Cloudflare Workers as static assets.
