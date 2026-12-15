# maxdoesprojects.com: plan and explanation

## What it is
A personal project portfolio at **maxdoesprojects.com**: a home page plus one page per project. The domain is bought at Cloudflare Registrar and the site is hosted for free on Cloudflare Pages. The code lives in its own repo at `C:\Users\maxim\Documents\Projects\maxdoesprojects`.

## Where to get the domain and what it costs
- **Where:** Cloudflare dashboard → *Domain Registration → Register Domains* → search `maxdoesprojects.com`. Check that it's still available first.
- **Yearly cost:** Cloudflare sells at cost with no markup, so a .com is about **$10–11 a year** and renews at the same price. WHOIS privacy and SSL (HTTPS) are free.
  - For comparison: Porkbun is about $11/yr. Namecheap and GoDaddy are cheap in the first year but renew at about $15–22/yr.
- **Hosting:** Cloudflare Pages is free (static site, HTTPS, custom domain).
- **Total:** about **$10–11 a year**.

## Who does what
- **Claude (no payment needed):** builds the full site locally, tests it, and commits it to git. Pushes to GitHub only after you confirm.
- **You (your account and card):** create the Cloudflare account, buy the domain, and connect the GitHub repo to Pages (steps below). Claude never asks for or handles payment details.
- The site is complete and viewable locally before any purchase. You can buy the domain whenever you want.

## How the site is built
Plain static HTML and CSS with a little JavaScript. There's no build step and nothing to install.

```
maxdoesprojects/
├── index.html            home: intro, project cards, about/contact
├── projects/<slug>.html  one page per project
├── css/style.css         the whole design (light and dark theme, mobile friendly)
├── assets/               favicon, project images
├── 404.html              "page not found" page
└── README.md             how to add a project and how to deploy
```

Starting projects:
- **Display Tennis:** remote-controlled live tennis scoreboard
- **SpeedTracker:** measures tennis ball speed during a point using YOLO
- **CA-Deck:** an Arduino-based Stream Deck-style device with a Python frontend
- **Lokens / tinySSB:** decentralized local cryptocurrency in an offline-first Android app (University of Basel, Spring 2025)
- **JabRef contribution:** software engineering course work on an open-source project

## Deploying (you, about 10 minutes)
1. Push the repo to GitHub. Claude can do this with your OK.
2. In Cloudflare: **Workers & Pages → Create → Pages → Connect to Git** → pick the `maxdoesprojects` repo.
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/`
3. Pages project → **Custom domains** → add `maxdoesprojects.com`, then `www.maxdoesprojects.com`. DNS is configured automatically because the domain is on Cloudflare.
4. Every later `git push` redeploys the site automatically.

## Checking it works
- Locally: double-click `index.html`, or run `python -m http.server 8000` in the folder and open http://localhost:8000. Click every card, open each project page, try a bad URL (404 page), and make the window narrow to check the mobile layout.
- After deploying: `https://maxdoesprojects.com` loads over HTTPS and `www` works too.
