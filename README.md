# maxdoesprojects.com

Personal project portfolio. Plain static HTML and CSS, with no build step.

## Run locally
Open `index.html` in a browser, or:

```
python -m http.server 8000
```

Then go to http://localhost:8000.

## Add a project
1. Copy a file in `projects/` (e.g. `speedtracker.html`) to `projects/<new-slug>.html` and edit the text.
2. Add a card for it in `index.html` inside `<div class="grid">`. Copy an existing `<a class="card">` block.
3. Commit and push. Cloudflare Pages redeploys automatically.

## Deploy (Cloudflare Pages)
- Workers & Pages → Create → Pages → Connect to Git → this repo
- Framework preset: None · Build command: *(empty)* · Output directory: `/`
- Custom domains → add `maxdoesprojects.com` and `www.maxdoesprojects.com`
