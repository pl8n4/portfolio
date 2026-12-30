# Pablo Lasarte - Portfolio

Personal portfolio site showcasing selected projects, publications, and background.

- Focus: backend systems, data engineering, applied ML
- Tech: React + TypeScript + Vite

## Sections

- **About** - bio, contact info, and social links
- **Projects** - selected work with modal write-ups, repo links, and embedded media
- **Publications** - research papers and presentations with an inline PDF viewer for posters
- **Beyond the Code** - photo gallery with a lightweight image preview modal

## Highlights

- Project cards open a detail modal with extended write-ups and links
- Inline PDF viewer for research poster content
- Keyboard-friendly interactions (ESC to close modals, focus managed on open/close)

## Getting started

### Prerequisites

- Node.js 18+ (recommended)
- npm

### Install and run

```bash
npm install
npm run dev
```

Then open the URL shown in the terminal (usually `http://localhost:5173`).

### Useful scripts

```bash
npm run build    # production build (outputs to dist/)
npm run preview  # serve the production build locally
npm run lint     # run ESLint
```

## Editing content

- Main content: `src/App.tsx` (projects, publications, about blurb, contact links)
- Styling: `src/styles/global.css`
- Static assets: `src/assets/` (images + PDFs)

## Deployment

The public portfolio is served at [pablolasarte.dev](https://pablolasarte.dev) by
Nginx on the home OptiPlex, via a dedicated Cloudflare Tunnel (not GitHub Pages).

- Push or merge changes to `main`. GitHub Actions installs dependencies, builds
  the Vite site, and publishes only the static output and source commit marker
  to the generated `production-build` branch.
- The OptiPlex checks for new builds every minute and switches to a validated
  release atomically. A failed build or download leaves the previous site live.
- No GitHub runner, inbound SSH connection, or GitHub credentials are required
  on the server. Do not edit the generated branch directly.
- Check the workflow in [Actions](https://github.com/pl8n4/portfolio/actions);
  verify the live commit at
  [deploy-version.txt](https://pablolasarte.dev/deploy-version.txt).

The server deployment configuration lives in `~/services/portfolio` on
the OptiPlex; see its local deployment runbook for manual checks and rollback.

## Contact

- Email: `pablo.lasarte1283@gmail.com`
- GitHub: https://github.com/pl8n4
- LinkedIn: https://www.linkedin.com/in/pablo-lasarte
