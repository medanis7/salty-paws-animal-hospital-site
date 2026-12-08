# Salty Paws Animal Hospital — Website Prototype

A fast, mobile-first website prototype for Salty Paws Animal Hospital in Flagler Beach, Florida.

## Structure

```
public/
  index.html            # Single-page site, renders content from JSON
  data/content.json     # All copy, services, team, FAQ, hours, contact details
  images/client/        # Real photos and logo from the client's current website
  robots.txt
  sitemap.xml
CLIENT_RESEARCH.md      # Brand extraction and honest asset verification log
PROJECT_BRIEF.md        # Outreach brief
```

## Run locally

```powershell
npx serve public
```

Then open http://localhost:3000. The page fetches `data/content.json`, so open it over HTTP rather than straight from the filesystem.

## Content editing

Everything visible on the page lives in `public/data/content.json`: navigation, hero copy, services, pharmacy, team, gallery, FAQ, appointment form labels and contact details. Edit the JSON and refresh; no build step.

## Deployment

Cloudflare Pages, production branch `main`:

```powershell
npx wrangler pages deploy public --project-name salty-paws-animal-hospital --branch main
```

Live at https://salty-paws-animal-hospital.pages.dev

## Note

No admin panel is included in this prototype by design.
