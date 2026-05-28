# markdownmarty.com

The landing page for [Markdown Marty](https://github.com/drew913s/MarkdownLanguageModel) — the markdown language model.

Single static `index.html`. No build step. Deploys to Cloudflare Pages.

```bash
# Preview locally
python3 -m http.server 8000
# → http://localhost:8000

# Deploy to Cloudflare Pages (after `wrangler login`)
wrangler pages deploy . --project-name=markdownmarty
```

## Files
- `index.html` — the page
- `_headers` — Cloudflare Pages headers (CSP-lite, cache policy)
- `_redirects` — added when there are routes to alias

© 2026 Rocktalk Holdings LLC · Apache 2.0
