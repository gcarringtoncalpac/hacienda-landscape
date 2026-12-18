# Hacienda Landscape — student deployment project

A static, one-page landscaping website concept for learning the GitHub-to-Cloudflare-Pages workflow. Built with plain HTML, CSS, and a small amount of JavaScript: no package install, build command, or framework required.

## Preview locally

Open `index.html` in a browser, or run a simple local server from this folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Publish with Cloudflare Pages

1. Sign in to the Cloudflare dashboard.
2. Open **Workers & Pages** and choose **Create application** → **Pages** → **Connect to Git**.
3. Authorize GitHub if prompted and select `gcarringtoncalpac/hacienda-landscape`.
4. Set the production branch to `main`.
5. Choose **None** for the framework preset.
6. Leave the build command blank and set the build output directory to `/` (the repository root).
7. Select **Save and Deploy**.

Cloudflare Pages will build and publish the static files. Subsequent commits pushed to `main` trigger new deployments automatically. The first project URL is expected to be `https://hacienda-landscape.pages.dev` if that Pages project name is available.

Official guide: https://developers.cloudflare.com/pages/get-started/git-integration/

## Suggested classroom walkthrough

- **Repository:** the project files live in GitHub, which stores the source and its history.
- **Commit:** each saved change is a snapshot with a message explaining what changed.
- **Deployment:** Cloudflare Pages takes the files from the connected branch and publishes them to the web.
- **Continuous deployment:** make a small edit to `index.html`, commit it to `main`, and watch Cloudflare deploy the update.

## Before using this as a real business website

This is a fictional classroom example, not a real landscaping company. The phone number (805-555-0147) and email address are placeholders. The service-area and service descriptions are illustrative, not verified business claims. Replace all demo details with accurate, authorized business information before public commercial use. Do not add invented testimonials, credentials, licenses, or project claims.

The page includes descriptive page metadata, semantic headings, responsive layout, accessible navigation basics, and a starter sitemap. The current canonical URL and sitemap assume the default Pages address; update both if a different domain is used. Local SEO requires truthful business details and a real, eligible business presence—metadata alone cannot guarantee rankings.
