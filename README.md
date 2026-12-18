# Hacienda Landscape — Astro static-site project

A one-page landscaping website concept for learning **Astro**, **GitHub**, and **Cloudflare Pages**. The site is built with Astro 7 and outputs pre-rendered static HTML, CSS, and JavaScript. It does not use server-side rendering or require a Cloudflare adapter.

## Project structure

```
.
├── public/
│   ├── favicon.svg
│   ├── robots.txt
│   └── sitemap.xml
├── src/
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
├── astro.config.mjs
├── package.json
└── README.md
```

## Run it locally

You need Node.js 22.23.4 or newer and npm.

```bash
npm install
npm run dev
```

Astro prints a local development URL in the terminal (usually http://localhost:4321).

To create and preview the production build:

```bash
npm run build
npm run preview
```

Astro writes the finished static site to the `dist/` folder.

## Deploy to Cloudflare Pages from GitHub

1. Sign in to the Cloudflare dashboard.
2. Open **Workers & Pages** and choose **Create application** → **Pages** → **Connect to Git**.
3. Authorize GitHub if prompted and select `gcarringtoncalpac/hacienda-landscape`.
4. Set the production branch to `main`.
5. Set the build configuration:

   | Setting | Value |
   | --- | --- |
   | Framework preset | Astro |
   | Build command | `npm run build` |
   | Build output directory | `dist` |
   | Root directory | `/` (repository root) |

6. Select **Save and Deploy**.

Cloudflare installs the dependencies, runs the Astro build, and publishes the generated `dist/` folder. New commits pushed to `main` trigger new deployments automatically.

Astro static sites do not need the Cloudflare adapter. The adapter is for features such as server-side/on-demand rendering; this project is intentionally static.

Official references:
- Astro static deployment: https://docs.astro.build/en/guides/deploy/
- Astro and Cloudflare: https://docs.astro.build/en/guides/deploy/cloudflare/
- Cloudflare Pages Git integration: https://developers.cloudflare.com/pages/get-started/git-integration/

## Classroom walkthrough

- **Astro source:** the editable page lives in `src/pages/index.astro`; global styles live in `src/styles/global.css`.
- **Components and frontmatter:** Astro lets you write page templates with an optional JavaScript frontmatter section between `---` fences.
- **Static generation:** `npm run build` converts the Astro source into browser-ready files in `dist/`.
- **GitHub:** commits preserve the source and its history.
- **Cloudflare Pages:** Pages builds the project from the connected GitHub branch and serves the generated static output.
- **Continuous deployment:** edit the Astro page, commit the change to `main`, and watch Cloudflare rebuild and publish it.

## Before using this as a real business website

This is a fictional classroom example, not a real landscaping company. The phone number (805-555-0147) and email address are placeholders. Service-area and service descriptions are illustrative, not verified business claims. Replace all demo details with accurate, authorized business information before public commercial use. Do not add invented testimonials, credentials, licenses, or project claims.

The page includes descriptive metadata, semantic headings, responsive layout, accessible navigation basics, and a starter sitemap. The canonical URL and sitemap assume the default Pages address; update both if a different domain is used. Local SEO requires truthful business details and a real, eligible business presence—metadata alone cannot guarantee rankings.
