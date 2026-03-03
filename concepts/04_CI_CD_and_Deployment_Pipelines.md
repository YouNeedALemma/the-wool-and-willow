# CI/CD and Deployment Pipelines: A Deep Dive for The Wool and Willow

## Why This Matters for Your Project

When The Wool and Willow's React website was a small side project, it was tempting to build it locally, test it once, and manually upload files to a server. That works fine—until it doesn't.

Imagine this scenario:
- You fix a typo in the "Venue Gallery" page
- You rebuild the React app locally
- You upload files via FTP/Azure Portal
- Three files upload successfully
- The fourth times out
- Your site is now broken—you're missing a critical CSS file
- Guests visiting the site see errors
- You spend an hour trying to figure out what went wrong
- You have no history of which version is actually live
- Your photographer reaches out asking why her portfolio images look corrupted

**Continuous Integration and Continuous Deployment (CI/CD) eliminates this entire category of problems.**

With a proper CI/CD pipeline, when you push code to GitHub:
1. Automated tests verify nothing is broken
2. The React app builds successfully
3. It deploys to a staging environment first (so you see it before guests do)
4. If everything passes, it automatically goes live
5. You have a complete audit trail of what deployed when and by whom
6. If something breaks, you can roll back in seconds

This document explains how this works, why it's built the way it is, and what to do when things go sideways.

---

## Part 1: The Foundation—Understanding Git

### Commits: Snapshots, Not Diffs

Most people think of Git as tracking "changes"—the differences between files. That's not quite right, and the distinction matters for understanding CI/CD.

**Git stores complete snapshots of your entire project at each commit.** When you commit code:

```
Commit: abc123d
├─ index.html (complete file)
├─ App.jsx (complete file)
├─ styles.css (complete file)
└─ package.json (complete file)
```

When you make another commit:

```
Commit: def456e
├─ index.html (complete file) — unchanged from abc123d
├─ App.jsx (complete file) — UPDATED
├─ styles.css (complete file) — unchanged from abc123d
└─ package.json (complete file) — unchanged from abc123d
```

Git *displays* it as a diff (showing only changes) for readability, but internally, each commit is a fully independent snapshot. This means:

- **You can jump to any commit and have a working version of your entire project** — no reconstruction needed
- **Rollbacks are trivial** — pick an old commit, and you're back there
- **Merging is mathematical** — Git can compare complete trees, not just line changes

### Branches: Pointers to Commits

A branch is nothing magical. It's just a **named pointer to a commit**.

```
main → abc123d (latest commit on main)
       ↑
       Entire history of commits before this

feature/gallery-update → def456e (latest on feature branch)
                          ↑
                          Shares history with main up to a point
```

When you create a branch, you're not copying files—you're creating a new pointer. When you switch branches, Git updates your working directory to match that commit.

### The Directed Acyclic Graph (DAG)

Git's entire structure is a **directed acyclic graph** of commits. "Directed" means commits flow in one direction (toward the future). "Acyclic" means you can never create a loop. "Graph" means commits can have multiple parents (merges).

```mermaid
gitGraph
    commit id: "Initial setup"
    commit id: "Add Hero Section"
    branch feature/gallery-update
    commit id: "Start gallery grid"
    commit id: "Add photo modal"
    checkout main
    commit id: "Update navbar"
    commit id: "Add testimonials"
    merge feature/gallery-update
    commit id: "Fix modal z-index"
```

Why does this matter for CI/CD? Because **every commit is a potential deployment target.** Git's structure makes it safe to test any version of your code at any point in history.

---

## Part 2: GitHub as a Collaboration Platform

### What GitHub Actually Is

GitHub is a **remote Git repository hosted in the cloud, plus a collaboration layer on top.**

When you push code to GitHub:
```
Your Computer (local repo)
    ↓ git push
GitHub (remote repo) ← keeps everything safe, accessible from anywhere
    ↓ (other team members can pull)
Another Computer (local repo)
```

### Repositories: Projects in GitHub

Your "The Wool and Willow" website is a repository (or "repo"). A repo is just a folder where Git is tracking changes.

Every repo contains:
- **The project files** (React code, package.json, etc.)
- **Complete Git history** (every commit ever made)
- **Configuration files** (`.github/workflows/` for CI/CD)
- **Branches** (main, staging, feature branches, etc.)

### Pull Requests: Proposing Changes

A pull request (PR) is **a structured way to propose changes and get feedback before they go live.**

Workflow:
1. You create a feature branch (e.g., `feature/gallery-enhancement`)
2. You make commits on that branch
3. You push to GitHub
4. You open a Pull Request: "I want to merge feature/gallery-enhancement into main"
5. Team members review your code
6. Automated tests run (CI!)
7. Once approved and tests pass, you merge

**Why do this instead of pushing directly to main?**
- **Prevents bad code from going live** — catches bugs before production
- **Creates an audit trail** — you can see why each change was made
- **Enables code review** — someone checks your work
- **Runs automated tests** — catches problems humans miss

### Code Review Checklist

When reviewing a PR for The Wool and Willow, a director with technical background might verify:

- Does the code solve the problem it claims to solve?
- Are there any obvious bugs or logic errors?
- Does it follow the project's style conventions?
- Will it work on different browsers?
- Did the CI pipeline pass (tests, builds, etc.)?
- Could this change cause problems elsewhere?

---

## Part 3: Continuous Integration (CI)

### The Problem CI Solves

Imagine this old workflow:
```
Developer 1: "I fixed the image gallery, code looks good to me"
Developer 2: "I optimized the testimonials component, tested locally"
Developer 1 merges their code first
Developer 2 merges their code second
They both touch the same component...
→ Merge conflict!
→ Developer 2 resolves the conflict by guessing
→ Code pushes to production
→ Gallery is now broken
```

**Continuous Integration means: Every time code is pushed, automatically run tests to catch problems.**

```
Developer 1: Pushes gallery fix
→ GitHub Actions automatically runs tests
→ Tests fail (gallery breaks something else)
→ CI blocks the merge
→ Developer 1 sees the error, fixes it locally, pushes again
→ Tests pass
→ Safe to merge

Developer 2: Pushes testimonials optimization
→ GitHub Actions runs tests
→ Tests pass
→ Safe to merge
```

### What Gets Tested?

For a React site like The Wool and Willow, automated tests catch:

| Type | Example |
|------|---------|
| **Unit tests** | Gallery component renders correct number of images |
| **Integration tests** | Clicking "Book Now" button shows the form, submits data correctly |
| **Build tests** | React app builds without errors, no missing dependencies |
| **Linting tests** | Code follows style standards (consistent spacing, naming, etc.) |

### How CI Works at the Technical Level

When you push a commit to GitHub:

```
git push origin feature/gallery-update
    ↓
GitHub receives the push
    ↓
GitHub reads .github/workflows/ci.yml (or similar config)
    ↓
GitHub starts a GitHub Actions job
    ↓
A fresh virtual machine (runner) boots up
    ↓
Runner clones your repository
    ↓
Runner executes the steps in your workflow:
  1. "Run npm install"
  2. "Run npm test"
  3. "Run npm run build"
    ↓
If all steps succeed → ✓ Green check on your PR
If any step fails → ✗ Red X on your PR
```

The key insight: **CI runs in a clean, isolated environment.** It's not testing "on your machine where you've been developing for three days." It's testing in a fresh state, exactly like a new developer checking out the code for the first time.

---

## Part 4: GitHub Actions Deep Dive

### Workflow Files: The Backbone of Automation

GitHub Actions are controlled by YAML files in your repository's `.github/workflows/` directory.

YAML (YAML Ain't Markup Language) is a simple, indentation-based format:

```yaml
# This is a comment
name: Deploy to Azure
on:
  push:
    branches: [main]
```

This says: "When code is pushed to the main branch, run this workflow."

### Anatomy of a Workflow

```yaml
# Workflow metadata
name: CI/CD Pipeline
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

# Jobs are sequences of steps that run together
jobs:
  build:
    # The type of machine to run on
    runs-on: ubuntu-latest

    # Steps execute in order
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm install

      - name: Run tests
        run: npm test

      - name: Build React app
        run: npm run build
```

**What each section means:**

- `name` — Human-readable label for this workflow
- `on` — Events that trigger this workflow (pushes, PRs, schedule, etc.)
- `jobs` — Parallel or sequential units of work
- `runs-on` — Which virtual machine to use (ubuntu-latest, windows-latest, etc.)
- `steps` — Individual commands or Actions to execute
- `uses` — Pre-built Actions from the marketplace (like setting up Node)
- `run` — Shell commands to execute

### The Actual Workflow for The Wool and Willow

When you set up GitHub Actions to deploy to Azure Static Web Apps, Azure generates a YAML file. Here's what a real one looks like, annotated:

```yaml
# Auto-generated workflow for Azure Static Web Apps deployment
name: Azure Static Web Apps CI/CD

# Triggers: when you push to main or open a pull request
on:
  push:
    branches:
      - main
      - staging
  pull_request:
    branches:
      - main
      - staging

# Environment variables available to all jobs
env:
  # Location where the React app builds to
  OUTPUT_LOCATION: "build"
  # Where npm should look for the React source
  APP_LOCATION: "."
  # Azure doesn't need a separate API location for this project
  API_LOCATION: ""
  # Node version
  NODE_VERSION: "18.x"

# Define jobs that will run
jobs:
  # First job: build and test the React app
  build_and_test:
    runs-on: ubuntu-latest
    name: Build and Test

    steps:
      # Step 1: Get the code from GitHub
      - name: Checkout repo
        uses: actions/checkout@v3
        with:
          # Fetch full history for better merge detection
          fetch-depth: 0

      # Step 2: Install Node.js runtime
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          # Match this to your package.json "engines" field
          node-version: ${{ env.NODE_VERSION }}
          # Cache npm packages to speed up future builds
          cache: "npm"

      # Step 3: Install dependencies (react, webpack, etc.)
      - name: Install dependencies
        # This reads package.json and installs everything in node_modules/
        run: npm ci
        # Note: "npm ci" (clean install) is safer than "npm install"
        # in CI environments because it's stricter about versions

      # Step 4: Run linting (code style checks)
      # Remove this if you don't have ESLint configured
      - name: Run linter
        run: npm run lint --if-present
        # The "--if-present" means: only run if this script exists

      # Step 5: Run automated tests
      # Remove this if you don't have Jest/testing-library tests
      - name: Run tests
        run: npm test -- --coverage --watchAll=false
        # Flags:
        #  --coverage: generate code coverage reports
        #  --watchAll=false: run once and exit (don't watch for changes)

      # Step 6: Build the React app for production
      # This creates optimized bundles in the "build" folder
      - name: Build React app
        run: npm run build
        # Creates: ./build/index.html, ./build/js/main.xyz.js, etc.

      # Step 7: Upload the built files as an artifact
      # This lets the next job (deploy) access the built React app
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: react-build
          path: ${{ env.OUTPUT_LOCATION }}
          # Retention: keep artifacts for 30 days (free tier limit)
          retention-days: 30

  # Second job: deploy to Azure Static Web Apps
  deploy:
    # This job only runs if build_and_test succeeds
    needs: build_and_test
    runs-on: ubuntu-latest
    name: Deploy to Azure

    # Only deploy on pushes to main, not on PRs
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    steps:
      # Step 1: Retrieve the built files from the previous job
      - name: Download artifacts
        uses: actions/download-artifact@v3
        with:
          name: react-build
          path: ${{ env.OUTPUT_LOCATION }}

      # Step 2: Deploy to Azure Static Web Apps
      # Azure provides this Action; it handles authentication via secrets
      - name: Deploy to Azure Static Web Apps
        uses: Azure/static-web-apps-deploy@v1
        with:
          # These are stored as GitHub Secrets for security
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}

          # Which branch triggered this (for Azure to know)
          repo_token: ${{ secrets.GITHUB_TOKEN }}

          # This is the action we want: deploy (vs build, review, etc.)
          action: "upload"

          # Where the built files are
          app_location: ${{ env.APP_LOCATION }}

          # Where Azure should look for the production build
          output_location: ${{ env.OUTPUT_LOCATION }}

      # Step 3: Post deployment summary (optional but helpful)
      - name: Deployment summary
        run: |
          echo "Deployment completed successfully!"
          echo "Your site is now live at: https://thewoolandwillow.azurestaticwebapps.net"

  # Third job: run only on pull requests to preview changes
  preview:
    runs-on: ubuntu-latest
    name: Preview Changes

    # Only run on pull requests, not pushes
    if: github.event_name == 'pull_request'
    needs: build_and_test

    steps:
      - name: Download artifacts
        uses: actions/download-artifact@v3
        with:
          name: react-build
          path: ${{ env.OUTPUT_LOCATION }}

      # For PRs, Azure creates a temporary preview URL
      # This lets reviewers see changes before merging
      - name: Deploy preview to Azure
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: "upload"
          app_location: ${{ env.APP_LOCATION }}
          output_location: ${{ env.OUTPUT_LOCATION }}
          # Azure will comment on the PR with the preview URL
```

### Understanding the Flow

Let me trace through what happens when you push a feature:

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GitHub as GitHub
    participant Runner as GitHub Runner<br/>(Virtual Machine)
    participant Azure as Azure<br/>Static Web Apps

    Dev->>GitHub: git push feature/gallery
    GitHub->>Runner: Start build_and_test job
    Runner->>Runner: npm ci (install dependencies)
    Runner->>Runner: npm run lint
    Runner->>Runner: npm test
    Runner->>Runner: npm run build
    Runner->>Runner: Upload artifacts
    Runner-->>GitHub: Job complete ✓
    GitHub->>GitHub: Merge PR

    Note over Dev,GitHub: At this point, if this was main branch...

    GitHub->>Runner: Start deploy job
    Runner->>Azure: Deploy build/ folder
    Azure-->>Runner: Success
    Runner-->>GitHub: Deployed
    GitHub->>Dev: Notify deployment complete
```

---

## Part 5: The Complete Pipeline for The Wool and Willow

### End-to-End Flow

```mermaid
graph TD
    A["Developer Edits<br/>Gallery Component"] -->|git commit| B["Commit on<br/>feature/gallery-update"]
    B -->|git push| C["GitHub Repository"]
    C -->|Webhook event| D["GitHub Actions<br/>Triggered"]

    D --> E["Job: Build & Test"]
    E --> E1["npm ci"]
    E1 --> E2["npm run lint"]
    E2 --> E3["npm test"]
    E3 --> E4["npm run build"]

    E4 -->|If all pass| F["Create Pull Request"]
    E4 -->|If any fail| G["❌ Red X on PR"]
    G -->|Developer sees error| A

    F --> H["Code Review<br/>by Team"]
    H -->|Approved| I["Merge to main"]

    I --> J["Push to main<br/>detected"]
    J --> K["Deploy Job Runs"]
    K --> L["Download build/"]
    L --> M["Upload to Azure<br/>Static Web Apps"]
    M --> N["DNS resolves to<br/>Azure servers"]
    N --> O["🌐 Live!<br/>thewoolandwillow.azurestaticwebapps.net"]

    O -->|Guests visit| P["See latest version"]
```

### What Happens at Each Stage

**Stage 1: Developer Commits**
```
Local Changes:
- gallery.jsx updated with new modal
- gallery.css updated with hover effects

Command: git add . && git commit -m "Add image lightbox modal to gallery"
Result: Creates snapshot abc123d with all files
```

**Stage 2: Push to GitHub**
```
Command: git push origin feature/gallery-modal

Local branch feature/gallery-modal now tracks:
github.com/thewoolandwillow/website/feature/gallery-modal
```

**Stage 3: GitHub Triggers Actions**
GitHub sees the push and:
- Reads `.github/workflows/deploy.yml`
- Sees: "on: push" includes this branch
- Starts a new job on a fresh ubuntu-latest runner

**Stage 4: Build Job Executes**
```
Runner boots → Gets code → npm ci → npm run lint → npm test → npm run build

If all succeed:
  build/ folder contains:
  ├── index.html (your React app's entry point)
  ├── js/
  │   └── main.abc123.js (minified React code)
  ├── css/
  │   └── main.xyz789.css (minified styles)
  └── images/ (optimized assets)

If anything fails:
  GitHub marks this commit with ❌
  Cannot be merged until fixed
```

**Stage 5: Code Review**
The PR page on GitHub shows:
- ✓ All checks passed
- Diff of changes (what changed from main)
- Comments from reviewers
- Link to preview environment (for staging)

**Stage 6: Merge to Main**
Once approved:
```
feature/gallery-modal ──→ main
(these branches are now pointing at the same commit)
```

**Stage 7: Production Deploy**
Because the push was to main:
```
deploy job runs:
  - Downloads the build/ artifacts
  - Uploads to Azure Static Web Apps
  - Azure updates its edge servers worldwide
  - CDN caches new files

Result: Guests see the new gallery immediately
```

---

## Part 6: Staging Environments and Pull Request Previews

### Why Staging Matters

Automated tests catch bugs, but they don't catch **"oops, I didn't notice the button was misaligned on mobile."** For that, you need humans to actually look at the site.

Azure Static Web Apps has a built-in solution: **staging environments per pull request.**

### How It Works

```mermaid
graph TD
    A["Open PR:<br/>feature/gallery"] -->|Deploy job runs| B["Azure creates<br/>staging URL"]
    B -->|Each PR gets unique URL| C["https://thewoolandwillow-pr-42.azurestaticwebapps.net"]
    C -->|Team reviews| D["'Looks good!' comment"]
    D -->|Merge PR| E["Deletes staging URL"]
    E -->|Redeploys main| F["Production URL updated"]
```

When you open a PR:
1. GitHub Actions builds your React app
2. Azure Static Web Apps deploys it to a **staging slot**
3. Azure posts a comment on your PR with the preview URL
4. You (and your team) can visit this URL and see *exactly* how it looks before it's live
5. If something looks wrong, you push more commits; Azure redeploys automatically
6. Once merged, the staging URL disappears, and production updates

This is **immensely valuable** for The Wool and Willow because:
- You can verify the gallery images render correctly on all devices
- You can test the booking form before guests use it
- Non-technical stakeholders can review changes without needing to run code locally

### Environment Variables: Staging vs. Production

Different environments often need different configurations:

| Aspect | Staging | Production |
|--------|---------|-----------|
| **Database** | Test database | Real customer data |
| **Email service** | Logs to console | Sends real emails |
| **Analytics** | Dev tracking | Real user tracking |
| **API endpoint** | https://api-dev.example.com | https://api.example.com |

You manage this with **environment variables:**

```yaml
# In .github/workflows/deploy.yml

steps:
  - name: Build React app
    run: npm run build
    env:
      # Environment variables visible to the build process
      REACT_APP_ENV: production
      REACT_APP_API_URL: https://api.thewoolandwillow.com
      REACT_APP_ANALYTICS_ID: ga-prod-12345
```

In your React code:
```javascript
// React automatically exposes REACT_APP_* variables
const apiUrl = process.env.REACT_APP_API_URL;
const env = process.env.REACT_APP_ENV;

if (env === 'production') {
  // Use production analytics
} else {
  // Use staging analytics
}
```

### Secrets: Keeping API Keys Safe

Never put API keys directly in your code or even in your workflow file. Use **GitHub Secrets:**

```yaml
# ❌ BAD: Exposes secret in log
- name: Deploy
  run: |
    curl -H "Authorization: Bearer sk_live_abc123xyz" \
         https://api.example.com/deploy

# ✓ GOOD: Uses secrets
- name: Deploy
  run: |
    curl -H "Authorization: Bearer ${{ secrets.AZURE_DEPLOY_TOKEN }}" \
         https://api.example.com/deploy
  env:
    AZURE_DEPLOY_TOKEN: ${{ secrets.AZURE_DEPLOY_TOKEN }}
```

Where do you define secrets?
- GitHub UI: Settings → Secrets and Variables → Actions → New repository secret
- You enter: Name = `AZURE_DEPLOY_TOKEN`, Value = `sk_live_abc123xyz`
- GitHub encrypts it and never shows the value again (even to you)
- In workflows, reference as `${{ secrets.AZURE_DEPLOY_TOKEN }}`

Secrets appear in GitHub logs as `***`, protecting them from exposure.

---

## Part 7: Handling Deployment Failures

### Common Failure Scenarios

#### Scenario 1: Build Fails (npm run build errors)

**Symptoms:**
- GitHub Actions shows ❌ on your PR
- The build job log shows error messages
- PR cannot be merged

**Example error:**
```
ERROR in ./src/pages/Gallery.jsx 45:12
Module not found: Can't resolve '@/utils/imageOptimizer'
```

**How to fix:**
1. Read the error message carefully (it tells you the exact problem)
2. Check the file path (did you spell it right?)
3. Make sure you ran `npm install` after adding the dependency
4. Commit the fix locally: `git add . && git commit -m "Fix import path"`
5. Push again: `git push origin feature/gallery-modal`
6. GitHub Actions automatically re-runs

#### Scenario 2: Tests Fail

**Symptoms:**
- Build succeeds, but tests fail
- Error shows a test assertion

**Example:**
```
FAIL  src/__tests__/Gallery.test.jsx
  ● Gallery › should display all images

    Expected: 12
    Received: 11
```

**How to fix:**
1. The test is checking for 12 images but found 11
2. Either: fix your code to return 12 images, or update the test if 11 is correct
3. Commit and push

#### Scenario 3: Deployment Succeeds but Site Broken

This is rarer but possible:

**Symptoms:**
- GitHub Actions shows ✓
- Site deployed to Azure
- But images won't load, or booking form broken
- Tests somehow passed

**Why it happens:**
- Test didn't cover this scenario
- Environment variable is missing in production
- Azure cached an old file
- External API is down

**How to fix:**
1. **Check Azure logs:** Azure Portal → your Static Web App → Deployment details
2. **Check browser console:** Open site, press F12, look for red errors
3. **Rollback:** Deploy an older, known-good version
4. **Fix the issue** locally and push again
5. **Add a test** to catch this in the future

### Rollback: Deploying an Older Version

If production is broken and you need an immediate fix:

**Option 1: Rollback via GitHub (Recommended)**
```
1. Find the last good commit (in your Git history)
2. Create a branch from that commit: git checkout -b hotfix/rollback abc123d
3. Push to main: git push origin hotfix/rollback:main
4. GitHub Actions deploys the old version
5. You're back to the known-good state
6. Fix the actual problem separately
```

**Option 2: Revert a Specific Commit**
```
1. Find the broken commit: git log (look for commits)
2. Revert it: git revert abc123d (creates a new commit that undoes abc123d)
3. git push origin main
4. GitHub Actions redeploys without the broken change
```

**Option 3: Manual Rollback in Azure Portal**
Azure keeps a history of deployments. You can:
1. Go to Azure Portal
2. Select your Static Web App
3. Deployment History → find the last good deployment
4. Click "Redeploy" → Azure serves that version again

All three work; Option 1 is clearest because it keeps Git history clean.

---

## Part 8: Branch Strategies

### Two Popular Approaches

#### Trunk-Based Development (Recommended for Small Teams)

```mermaid
gitGraph
    commit id: "Initial site"
    commit id: "Gallery component"
    branch feature/hero-section
    commit id: "Design hero"
    commit id: "Add carousel"
    checkout main
    merge feature/hero-section
    commit id: "Fix button color"
    branch feature/testimonials
    commit id: "Testimonial card"
    checkout main
    merge feature/testimonials
    commit id: "Optimize images"
```

**Rules:**
- `main` is always deployable
- Features are short-lived (2-3 days maximum)
- Merge frequently
- Every merge goes to production

**Pros:**
- Simpler
- Fewer merge conflicts
- Code stays fresh

**Cons:**
- Requires solid test coverage
- Can be chaotic with many developers

#### Git Flow (More Structured)

```mermaid
gitGraph
    commit id: "v1.0 released"
    branch develop
    commit id: "Plan v1.1"
    branch feature/gallery-modal
    commit id: "Modal HTML"
    commit id: "Modal styles"
    checkout develop
    merge feature/gallery-modal
    branch feature/booking-form
    commit id: "Form fields"
    checkout develop
    merge feature/booking-form
    branch release/v1.1
    commit id: "Version bump"
    commit id: "Final tests"
    checkout main
    merge release/v1.1
    commit id: "v1.1 released"
    checkout develop
    merge release/v1.1
    commit id: "Post-release cleanup"
```

**Branches:**
- `main` — only releases, stable
- `develop` — integration branch, may be unstable
- `feature/*` — individual features
- `release/*` — preparing a release
- `hotfix/*` — emergency fixes to production

**Pros:**
- Clear structure
- Can stage releases without blocking development

**Cons:**
- More branches to manage
- More merge conflicts
- Slower time-to-production

### Recommendation for The Wool and Willow

**Use trunk-based development** because:
- Small team (probably 1-3 developers)
- Simpler = fewer mistakes
- Faster to get changes live
- Wedding season changes happen quickly

Rules:
- `main` is production
- Every feature gets a PR with review
- Tests must pass before merging
- Deploy on merge to main (automatic)
- Keep feature branches alive for max 3 days
- Commit frequently (daily at minimum)

---

## Part 9: Monitoring Deployments

### GitHub Actions Dashboard

After pushing code, go to your repository on GitHub:
- Click **"Actions"** tab
- See all workflow runs (builds and deployments)
- Click any run to see logs

Each run shows:
```
✓ build_and_test (3m 24s)
  ✓ Checkout repo (5s)
  ✓ Set up Node.js (8s)
  ✓ Install dependencies (1m 30s)
  ✓ Run linter (12s)
  ✓ Run tests (45s)
  ✓ Build React app (18s)

✓ deploy (1m 10s)
  ✓ Download artifacts (3s)
  ✓ Deploy to Azure Static Web Apps (1m 5s)
  ✓ Deployment summary (2s)
```

Click any step to expand and see detailed logs.

### Azure Portal Monitoring

Go to Azure Portal (portal.azure.com):
1. Search for "Static Web Apps"
2. Click your app: "thewoolandwillow"
3. **Deployment history** shows every deployment with timestamp
4. **Environment variables** shows what's configured
5. **Functions** section (if you have any)

### Checking If It Actually Deployed

```bash
# Check the live site
curl -I https://thewoolandwillow.azurestaticwebapps.net

# Response headers will show:
# Server: Microsoft-IIS/10.0
# X-Powered-By: ASP.NET

# Compare with your local build
npm run build
# Then check build/index.html locally
```

### Monitoring Errors

Set up error tracking (optional but recommended):
- **Sentry** — catches JavaScript errors on live site
- **Azure Application Insights** — built into Azure
- **LogRocket** — records user sessions (helps debug issues)

For The Wool and Willow, at minimum:
- Check your site manually after each deployment
- Ask team members to test the booking form
- Monitor for guest complaints about broken features

---

## Part 10: Troubleshooting Guide

### Deployment Checklist

When something goes wrong, follow this flowchart:

```mermaid
flowchart TD
    A["Deployment Issue?"] -->|Check GitHub Actions| B["Did the workflow run?"]

    B -->|No| C["Check: Did you push to main?"]
    C -->|No| D["❌ Push to main to trigger deployment"]
    C -->|Yes| E["Check: Is GitHub Actions enabled?"]
    E -->|No| F["❌ Enable in Settings > Actions"]
    E -->|Yes| G["❌ GitHub may be down - check status.github.com"]

    B -->|Yes| H["Did build job succeed?"]
    H -->|No| I["Read build logs in GitHub Actions"]
    I -->|npm error| J["❌ Missing dependency or syntax error"]
    I -->|import error| K["❌ File path typo or missing file"]
    I -->|test error| L["❌ Update tests or fix code"]

    H -->|Yes| M["Did deploy job succeed?"]
    M -->|No| N["Check secrets in Settings > Secrets"]
    N -->|AZURE_DEPLOY_TOKEN missing| O["❌ Add to GitHub Secrets"]
    N -->|Secrets correct| P["❌ Azure account may have issues"]

    M -->|Yes| Q["Check live site"]
    Q -->|Site loads| R["Is content correct?"]
    R -->|Yes| S["✓ Success!"]
    R -->|No| T["Check: Are env vars correct?"]
    T -->|Wrong env vars| U["❌ Update in .github/workflows/"]
    T -->|Env vars correct| V["Check browser cache"]
    V -->|Clear cache| S

    Q -->|Site broken/404| W["Check: Azure status"]
    W -->|Site down| X["❌ Azure experiencing outage"]
    W -->|Site up| Y["Check: Did deployment actually complete?"]
    Y -->|Incomplete| Z["Redeploy from Azure Portal"]
```

### Common Issues and Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| "Module not found" error | Typo in import path or missing `npm install` | Check spelling, run `npm install`, commit, push |
| Tests timeout | Tests taking too long | Remove slow tests, use mocks instead of real API calls |
| Build succeeds but site 404s | React app not in correct build folder | Check `OUTPUT_LOCATION` in workflow matches React output |
| Site works locally, broken in production | Missing environment variable | Set missing `REACT_APP_*` variables in workflow |
| Images won't load | Azure CDN cached old version | Go to Azure Portal → Purge cache |
| Secrets not working | Typo in secret name | Remember: `${{ secrets.SECRET_NAME }}` is case-sensitive |
| Deployment took 10 minutes | Runner starting up + npm install slow | Caching helps; use `cache: npm` in setup-node action |
| Can't see PR preview URL | Preview job didn't run | Check `if:` condition in preview job allows PRs |

### Debug: Check What's Actually Deployed

If the site looks wrong, confirm what's live:

```bash
# Option 1: Check GitHub Actions
# Verify the last deploy job succeeded

# Option 2: Check timestamps
# Open live site, check <head> meta tag:
# <meta name="deployment-date" content="2026-03-03T14:30:00Z">

# Option 3: Look at build artifacts
# In GitHub Actions, "Artifacts" section shows uploaded files
# If no artifacts, build failed (check logs)

# Option 4: Azure Deployment History
# Go to Azure Portal and verify the timestamp matches when you pushed

# Option 5: Browser DevTools
# Open live site, press F12
# Network tab → look at index.html response
# Check Last-Modified timestamp
```

---

## Part 11: Security Considerations

### Secrets Management

Never commit secrets to Git:

```bash
# ❌ BAD: Committed to GitHub (public!)
export AZURE_API_TOKEN="sk_live_xyz123"
git add secrets.sh
git commit -m "Add config"
git push

# ✓ GOOD: Stored in GitHub Secrets (encrypted!)
# Add via GitHub UI
# Reference in workflow: ${{ secrets.AZURE_API_TOKEN }}
```

If you accidentally commit a secret:
```bash
# Remove it from history (it's still in Git history, though!)
git rm secrets.sh
git commit -m "Remove secrets"
git push

# Actually, contact GitHub support to nuke it from history
# Or assume the key is compromised and rotate it
```

### Branch Protection

Prevent accidental bad deploys:

On GitHub:
1. Go to repository Settings → Branches
2. Add rule for `main` branch
3. Enable: "Require a pull request before merging"
4. Enable: "Dismiss stale pull request approvals"
5. Enable: "Require status checks to pass before merging"

Now:
- Can't push directly to main
- Must go through PR
- Cannot merge until tests pass
- Cannot merge until reviewed

### Deployment Approval (Optional)

For maximum safety, require manual approval before production deploy:

```yaml
deploy:
  needs: build_and_test
  runs-on: ubuntu-latest
  environment: production  # Requires manual approval!

  steps:
    - name: Deploy to Azure
      uses: Azure/static-web-apps-deploy@v1
      # ... rest of deploy config
```

Then GitHub requires:
1. Someone clicks "Review deployments"
2. Selects "Approve for production"
3. Adds optional comment
4. Only then does the deploy proceed

This is useful if:
- Big team where deployments need oversight
- Strict compliance requirements
- Deploying during business hours only

For The Wool and Willow, this is probably overkill unless you have a compliance requirement.

---

## Part 12: Advanced Topics

### Caching Dependencies

npm install takes time. Speed it up:

```yaml
- uses: actions/setup-node@v3
  with:
    node-version: '18'
    cache: 'npm'  # Caches ~/.npm automatically
```

First build: 90 seconds (downloads everything)
Subsequent builds: 10 seconds (uses cache)

### Artifact Retention

```yaml
- uses: actions/upload-artifact@v3
  with:
    name: react-build
    path: build
    retention-days: 30  # Delete after 30 days
```

Keeps storage cost down; you don't need year-old builds.

### Matrix Builds

Test on multiple Node versions:

```yaml
strategy:
  matrix:
    node-version: ['16.x', '18.x', '20.x']

steps:
  - uses: actions/setup-node@v3
    with:
      node-version: ${{ matrix.node-version }}
```

Runs build 3 times in parallel, one per Node version. Catches version-specific bugs.

### Scheduled Deployments

Deploy on a schedule (e.g., nightly builds):

```yaml
on:
  schedule:
    - cron: '0 2 * * *'  # 2 AM UTC every day
```

Useful for rebuilding static sites, pinging health checks, etc. (Not needed for The Wool and Willow.)

---

## Conclusion: Why CI/CD Matters for The Wool and Willow

Remember the deployment horror story at the beginning?

With a proper CI/CD pipeline:
- **Confidence** — Every deployed version passed automated tests
- **Speed** — Deployment is automatic, not manual
- **History** — Know exactly who changed what when
- **Safety** — Preview changes before they go live
- **Rollback** — Revert bad changes in seconds
- **Scaling** — As you add features, you don't get slower

For a business like The Wool and Willow, where your website is your storefront:
- Brides trust you with their wedding date
- Every second of downtime costs bookings
- Bugs damage your reputation

A solid CI/CD pipeline means:
- Your site is always working
- You deploy with confidence
- Bugs are caught before guests see them
- You spend less time firefighting deployments, more time improving the product

You've now got the knowledge to understand:
- Why your developer set up GitHub Actions
- How to read deployment logs when something goes wrong
- How to safely test changes before they go live
- How to rollback if disaster strikes

The future of your wedding venue website is in good hands.

---

## Quick Reference

### Commands You'll Use

```bash
# Create a feature branch
git checkout -b feature/my-feature

# See what you changed
git status
git diff

# Commit changes
git add .
git commit -m "Add image gallery modal"

# Push to GitHub
git push origin feature/my-feature

# On GitHub, open a Pull Request
# (happens via web UI)

# After approval, merge on GitHub web UI
# GitHub Actions automatically deploys to Azure

# If something breaks:
git log  # Find good commit
git revert abc123  # Undo that commit
git push origin main  # Push revert
```

### GitHub URLs You'll Visit

- See workflow runs: `github.com/thewoolandwillow/website/actions`
- See deployment history: Azure Portal → Static Web Apps → "thewoolandwillow"
- Configure secrets: `github.com/thewoolandwillow/website/settings/secrets/actions`
- View PR preview: Comment on PR (Azure posts preview URL automatically)

### Glossary

| Term | Means |
|------|-------|
| **Commit** | Snapshot of your code at a point in time |
| **Branch** | Pointer to a commit, allows parallel development |
| **Pull Request** | Proposal to merge one branch into another |
| **Merge** | Combine two branches' code |
| **CI** | Automatically test code on every push |
| **CD** | Automatically deploy code after tests pass |
| **Runner** | Virtual machine where GitHub Actions runs |
| **Job** | Unit of work in a workflow (can run in parallel) |
| **Step** | Individual command in a job |
| **Artifact** | Files saved from one job for use by another |
| **Secret** | Encrypted credential (API keys, tokens) |
| **Environment variable** | Configuration available to code during build |
| **Rollback** | Deploy an older, known-good version |
| **Staging** | Test environment that mirrors production |
| **Preview environment** | Temporary site for PR review |

---

**Document Version:** 1.0
**Last Updated:** March 3, 2026
**For:** The Wool and Willow Wedding Venue
**By:** Technical Concepts Library
