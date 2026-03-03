# The Wool & Willow — Wedding Venue Website

A React single-page application for The Wool & Willow, a heritage wedding venue. Built with React 18, Tailwind CSS, and React Router.

**Live domain:** thewoolandwillow.store (thewoolandwillow.com.au pending verification)

---

## Quick Start (Get It Running in 5 Minutes)

### What you'll need first

You need **Node.js** installed on your machine. This is the runtime that lets your computer execute JavaScript outside of a browser — it powers the build tools, the dev server, and package management.

**Check if you already have it:**

```bash
node --version
```

If that prints something like `v20.x.x` or `v22.x.x`, you're good. If it says "command not found", install it:

**macOS:**
```bash
# Option A: Download the installer from https://nodejs.org (LTS version)
# Option B: If you have Homebrew installed:
brew install node
```

**Windows:**
```
Download the LTS installer from https://nodejs.org and run it.
Accept the defaults. Restart your terminal after installation.
```

**Linux (Ubuntu/Debian):**
```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Node.js comes bundled with **npm** (Node Package Manager) — that's the tool we use to install project dependencies. Verify both:

```bash
node --version    # Should print v18+ (we recommend v20 or v22)
npm --version     # Should print 9+ or 10+
```

### Running the current version (no build step needed)

The current site is a self-contained HTML file that loads its dependencies from CDN. This means you can view it right now with zero setup:

1. Open `index.html` in your browser (double-click it, or drag it into a browser window)
2. That's it — the full site loads with all routing, animations, and photos

> **Note:** Because it uses client-side routing (React Router), refreshing on a sub-page (e.g. `/about`) will show a 404 when opened as a file. Navigate via the menu instead. This won't be an issue once deployed to Azure.

---

## Project Structure

```
the_wool_and_willow/
│
├── index.html                  ← The complete React SPA (current build)
├── README.md                   ← You are here
│
├── img/                        ← Venue photography (optimised names)
│   ├── shed-night.jpeg         ← Hero image — venue entrance at night
│   ├── exterior-day.png        ← Daytime exterior with barrel tables
│   ├── glamping-sunset.png     ← Bell tents at sunset
│   ├── ceremony-couple.jpeg    ← Couple walking from ceremony
│   ├── ceremony-wide.jpg       ← Wide ceremony shot with parasols
│   ├── homestead.jpeg          ← Homestead building exterior
│   ├── chandeliers.jpeg        ← Ring chandeliers interior detail
│   ├── table-setup.jpeg        ← Elegant table setting
│   ├── outdoor-sunset.jpeg     ← Outdoor area at dusk
│   ├── fireplace.jpeg          ← Brick fireplace
│   ├── shed-evening.jpg        ← Shed during event, guests mingling
│   ├── garden-sunset.jpg       ← Garden path with dramatic sunset
│   ├── garden-details.jpg      ← Garden with wicker sculpture
│   ├── hay-truck.jpg           ← Vintage Thames Trader truck
│   ├── fountain.jpg            ← Stone fountain with hedging
│   ├── reception-full.jpg      ← Packed reception, chandeliers lit
│   └── band.jpeg               ← Live band in the shed
│
├── photos/                     ← Original uploads (unmodified)
│
├── concepts/                   ← Educational reference docs
│   ├── 01_DNS_Demystified.md
│   ├── 02_How_the_Web_Serves_a_Page.md
│   ├── 03_React_and_the_SPA_Model.ipynb
│   ├── 04_CI_CD_and_Deployment_Pipelines.md
│   ├── 05_Email_Infrastructure.ipynb
│   ├── 06_Azure_Cloud_Fundamentals.md
│   ├── 07_Web_Security_Essentials.md
│   ├── 08_Notion_as_a_Project_Platform.md
│   └── 09_AI_Assisted_Project_Management.md
│
└── THE_WOOL_AND_WILLOW_Strategy.md  ← Launch strategy document
```

---

## Future: Migrating to a Vite Build

The current `index.html` is a fully working prototype that loads React, Tailwind, and Babel from CDN. For production, we'll migrate to a proper Vite build. This gives us faster page loads (pre-compiled JSX, tree-shaken CSS, minified bundles), a local dev server with hot reload, and a `dist/` folder that Azure Static Web Apps deploys automatically.

When we're ready, the migration steps are:

### 1. Scaffold the Vite project

```bash
# From the project root directory
npm create vite@latest . -- --template react

# This will create:
#   package.json      ← Project manifest and dependency list
#   vite.config.js    ← Build configuration
#   src/              ← Source code directory
#   public/           ← Static assets (images go here)
```

### 2. Install dependencies

```bash
npm install
```

This reads `package.json` and downloads everything listed under `dependencies` and `devDependencies` into a `node_modules/` folder. This folder is large (often 200MB+) but is NOT committed to Git — it's listed in `.gitignore` and recreated by running `npm install` on any machine.

**What gets installed:**
- **react** and **react-dom** — The UI framework
- **react-router-dom** — Client-side page routing
- **tailwindcss** — Utility-first CSS framework
- **vite** — Build tool and dev server
- **@vitejs/plugin-react** — Vite's React integration (handles JSX transformation)

### 3. Install Tailwind CSS

```bash
npm install -D tailwindcss @tailwindcss/vite
```

Then add the plugin to `vite.config.js`:

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

And import Tailwind in your main CSS file (`src/index.css`):

```css
@import "tailwindcss";
```

### 4. Move code into components

Split the monolithic `index.html` into proper React component files:

```
src/
├── main.jsx              ← Entry point (renders <App />)
├── App.jsx               ← Router setup, layout wrapper
├── index.css             ← Global styles + Tailwind import
├── components/
│   ├── Navbar.jsx        ← Navigation bar
│   ├── Footer.jsx        ← Site footer
│   ├── Hero.jsx          ← Reusable hero banner
│   └── Lightbox.jsx      ← Gallery lightbox modal
├── pages/
│   ├── Home.jsx
│   ├── About.jsx
│   ├── Spaces.jsx
│   ├── Gallery.jsx
│   ├── Packages.jsx
│   └── Contact.jsx
└── data/
    ├── gallery.js        ← Photo metadata array
    ├── packages.js       ← Pricing data
    └── faq.js            ← FAQ content
```

### 5. Run the dev server

```bash
npm run dev
```

This starts a local development server (usually at `http://localhost:5173`). Changes you make to any file are reflected in the browser instantly — no manual refresh needed. Press `Ctrl+C` to stop the server.

### 6. Build for production

```bash
npm run build
```

This compiles everything into a `dist/` folder containing optimised, minified static files ready for deployment. The `dist/` folder is what Azure Static Web Apps serves to visitors.

To preview the production build locally:

```bash
npm run preview
```

---

## Deployment (Azure Static Web Apps)

### How it works

Our deployment pipeline is fully automated via GitHub Actions:

```
You push code to GitHub (main branch)
        ↓
GitHub Actions triggers automatically
        ↓
Runs: npm install → npm run build
        ↓
Uploads dist/ folder to Azure Static Web Apps
        ↓
Site is live at thewoolandwillow.store
```

You never need to manually upload files or SSH into a server. Push to `main` = site updates.

### First-time setup

1. **Create a GitHub repository** and push the project code
2. **In Azure Portal** → Create Resource → Static Web App
3. Connect to your GitHub repo during the creation wizard
4. Azure auto-generates a GitHub Actions workflow file (`.github/workflows/azure-static-web-apps-*.yml`)
5. Configure build settings:
   - **App location:** `/`
   - **Output location:** `dist`
6. Push the workflow file to GitHub — first deployment triggers automatically

### SPA routing config

Create `staticwebapp.config.json` in the project root so React Router works correctly (otherwise refreshing `/about` would return a 404):

```json
{
  "navigationFallback": {
    "rewrite": "/index.html",
    "exclude": ["/img/*", "/assets/*"]
  }
}
```

This tells Azure: "If someone requests a URL that doesn't match a real file, serve `index.html` instead and let React Router handle it."

---

## DNS Configuration

Once Azure Static Web App is live, point the domain to it:

| Record | Host | Value | Purpose |
|---|---|---|---|
| CNAME | `www` | `<app-name>.azurestaticapps.net` | www subdomain |
| A | `@` | Azure-provided IP | Root domain |
| TXT | `@` | Verification string from Azure | Proves ownership |

Azure auto-provisions a free SSL certificate once DNS validates (usually within minutes).

---

## Email Setup (Zoho Mail)

Additional DNS records for custom domain email:

| Record | Host | Value | Purpose |
|---|---|---|---|
| MX | `@` | `mx.zoho.com.au` (priority 10) | Mail routing |
| MX | `@` | `mx2.zoho.com.au` (priority 20) | Backup |
| MX | `@` | `mx3.zoho.com.au` (priority 50) | Backup |
| TXT | `@` | `v=spf1 include:zoho.com.au ~all` | Anti-spam |
| CNAME | `zmail._domainkey` | Zoho-provided value | Email signing |
| TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:...` | Email policy |

---

## Common Commands Reference

| Command | What it does |
|---|---|
| `npm install` | Install all project dependencies |
| `npm run dev` | Start local dev server with hot reload |
| `npm run build` | Create optimised production build in `dist/` |
| `npm run preview` | Preview production build locally |
| `git status` | See what files have changed |
| `git add .` | Stage all changes for commit |
| `git commit -m "message"` | Save a snapshot of your changes |
| `git push` | Push to GitHub (triggers auto-deploy) |

---

## Troubleshooting

**"command not found: node"**
Node.js isn't installed or isn't on your PATH. Re-install from nodejs.org and restart your terminal.

**"npm install" is slow or hangs**
First run can take a minute or two — it's downloading ~200MB of dependencies. If it hangs, check your internet connection. Try `npm install --verbose` for detailed output.

**"node_modules" folder is huge — should I worry?**
No. This is normal. It's not committed to Git (it's in `.gitignore`). Every developer regenerates it locally by running `npm install`.

**Page shows blank white screen**
Open browser DevTools (F12 → Console tab) and look for red errors. Most common cause: a missing import or syntax error in JSX.

**Refreshing a page shows 404 (local file)**
This is expected when opening `index.html` as a file. Client-side routing needs a server. Use `npm run dev` for a proper dev server, or navigate via the menu.

**Images not loading**
Check that the `img/` folder is in the same directory as `index.html` (or `public/` for the Vite build). Check browser DevTools → Network tab for 404s on image requests.

**CSS changes not appearing**
Hard-refresh with `Ctrl+Shift+R` (or `Cmd+Shift+R` on Mac) to bypass browser cache. If using the dev server, changes should appear automatically.

---

## Team & Project Management

This project is managed in Notion. The workspace includes a Project Tracker (tasks), Decision Log, Knowledge Base, and Session Logs. Claude (AI assistant) has direct API access and keeps the workspace updated during working sessions.

See `THE_WOOL_AND_WILLOW_Strategy.md` for the full launch strategy.

---

*Last updated: 3 March 2026*
