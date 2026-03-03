# The Wool & Willow — Launch Strategy & Research Plan

**Prepared for:** Ollie
**Date:** 3 March 2026
**Scope:** Domain acquisition, React SPA build, Azure hosting, DNS configuration, email integration

---

## Executive Summary

This document outlines the full strategy for launching **thewoolandwillow.com.au** — a wedding venue website built as a React SPA, hosted on Azure Static Web Apps (free tier), with custom domain email via Zoho Mail. The approach prioritises lean startup economics: near-zero recurring costs while delivering a professional, full-featured platform.

**Estimated total cost:** ~A$25–50 upfront (domain) + $0/month ongoing (hosting + email on free tiers)

---

## Phase 1: Domain Purchase — thewoolandwillow.com.au

### 1.1 Eligibility Requirements

Registering a `.com.au` domain requires:

- A valid **Australian Business Number (ABN)** or **Australian Company Number (ACN)**
- An **Australian address** on file
- The domain name must be an exact match, abbreviation, or closely connected to the registrant's business name
- The ABN/ACN must remain active for the life of the domain registration

**Action required before purchase:** Confirm you have an active ABN/ACN for a business entity connected to "The Wool and Willow" (or similar). If not, you'll need to register one first — an ABN can be obtained free at abr.gov.au.

### 1.2 Registrar Comparison

| Registrar | First Year (est.) | Renewal (est.) | Notes |
|---|---|---|---|
| **VentraIP** | ~A$15–20 | ~A$20–30/yr | Australian-owned, good local support |
| **Namecheap** | ~A$10–15 | ~A$15–25/yr | International, cheap, well-known |
| **CrazyDomains** | ~A$10–20 | ~A$20–35/yr | AU-based, frequent promos |
| **GoDaddy AU** | ~A$10–20 (promo) | ~A$25–40/yr | Higher renewals, big ecosystem |
| **Cloudflare Registrar** | At-cost pricing | At-cost | No markup, but .com.au support varies |

**Recommendation:** VentraIP or Namecheap. VentraIP is Australian-owned with strong local support. Namecheap is generally cheapest. Both handle .com.au eligibility verification smoothly.

### 1.3 Purchase Checklist

1. Verify ABN/ACN is active and connected to "The Wool and Willow"
2. Search for `thewoolandwillow.com.au` availability at chosen registrar
3. Register for 2 years (locks in current pricing before auDA fee increases)
4. Set up registrar account with Australian address details
5. Complete purchase — domain should go live within minutes to 24 hours

---

## Phase 2: Build the React SPA

### 2.1 Architecture Overview

```
thewoolandwillow.com.au/
├── React SPA (Vite + React 18+)
├── Tailwind CSS for styling
├── React Router for client-side navigation
├── Static JSON / Markdown for content (no backend needed initially)
└── Contact form via Formspree or similar (free tier)
```

**Why Vite + React?** Fast build times, excellent dev experience, produces optimised static assets perfect for Azure Static Web Apps.

### 2.2 Site Map — Full Platform

| Page | Purpose | Key Features |
|---|---|---|
| **Home** | Hero landing page | Full-bleed hero image, tagline, CTAs |
| **About** | The venue story | History, team, philosophy |
| **Spaces** | Venue spaces/rooms | Photo gallery, capacity info, floor plans |
| **Gallery** | Photo portfolio | Lightbox gallery, filterable by category |
| **Packages & Pricing** | Pricing tiers | Comparison table, seasonal pricing |
| **Availability** | Booking calendar | Interactive calendar showing available dates |
| **Testimonials** | Client reviews | Carousel/grid of reviews with photos |
| **Blog** | Content marketing | Markdown-powered blog posts |
| **Vendor Directory** | Preferred vendors | Categorised list of partner vendors |
| **Client Portal** | Existing bookings | Login, timeline, document sharing, checklist |
| **Contact** | Enquiry form | Form with date picker, phone, map embed |

### 2.3 Tech Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Build tool | **Vite** | Fastest React build tool, excellent DX |
| Styling | **Tailwind CSS** | Utility-first, consistent design, small bundle |
| Routing | **React Router v6** | Industry standard SPA routing |
| Forms | **Formspree (free)** | No backend needed, 50 submissions/month free |
| Blog content | **Markdown files** | Git-managed, no CMS cost |
| Calendar | **Custom React component** | Simple availability display from JSON data |
| Client portal | **Auth0 free tier** | 7,500 active users free, social login |
| Image hosting | **Azure Blob Storage** | Cheap, CDN-backed, or use optimised static assets |

### 2.4 Development Phases

**Sprint 1 (Tonight/This Session):**  Build the core scaffold — Home, About, Gallery, Contact, navigation, responsive layout. This is the "mock app" deliverable.

**Sprint 2 (Future):** Packages, Availability calendar, Testimonials, Vendor Directory

**Sprint 3 (Future):** Blog engine, Client Portal with Auth0, admin features

---

## Phase 3: Azure Hosting Setup

### 3.1 Azure Account Setup

1. Navigate to **portal.azure.com**
2. Sign up with your Microsoft account (or create one)
3. Azure offers **A$200 free credit** for new accounts (valid 30 days) plus always-free services
4. No credit card required for free-tier-only usage (though Azure may request one for verification)

### 3.2 Azure Static Web Apps — Free Tier

| Feature | Free Tier | Standard ($9/mo) |
|---|---|---|
| Custom domains | **2** | 5 |
| SSL certificates | **Free, automatic** | Free, automatic |
| Storage per env | **250 MB** | 500 MB |
| Staging environments | **3** | 10 |
| Bandwidth | **100 GB/month** | 100 GB/month |
| API (Azure Functions) | **Managed** | Managed + bring your own |
| SLA | None | 99.95% |

**The free tier is more than sufficient** for a wedding venue site. You get custom domain support, free SSL, and GitHub Actions CI/CD out of the box.

### 3.3 Deployment Pipeline

```
GitHub Repository
    ↓  (push to main)
GitHub Actions (auto-triggered)
    ↓  (npm install → npm run build)
Azure Static Web Apps
    ↓  (auto-deployed)
thewoolandwillow.com.au (live)
```

**Setup steps:**

1. Create a GitHub repository for the project
2. In Azure Portal → Create Resource → Static Web App
3. Connect to your GitHub repo during creation
4. Azure automatically generates a GitHub Actions workflow file
5. Configure build settings: `app_location: "/"`, `output_location: "dist"` (for Vite)
6. Every push to `main` automatically builds and deploys

### 3.4 SPA Routing Configuration

Create `staticwebapp.config.json` in the project root:

```json
{
  "navigationFallback": {
    "rewrite": "/index.html",
    "exclude": ["/assets/*", "/images/*"]
  }
}
```

This ensures React Router handles all navigation correctly.

---

## Phase 4: DNS Configuration

### 4.1 Overview

Once the domain is purchased and Azure Static Web App is created, you need to point the domain to Azure.

### 4.2 DNS Records Required

| Record Type | Host/Name | Value | Purpose |
|---|---|---|---|
| **CNAME** | `www` | `<your-app>.azurestaticapps.net` | Points www subdomain to Azure |
| **A** | `@` (root) | Azure-provided IP | Points root domain to Azure |
| **TXT** | `@` | Verification string from Azure | Proves domain ownership |

**Note:** Azure Static Web Apps provides the exact values during custom domain setup in the portal. The process is guided.

### 4.3 DNS Configuration Steps

1. In Azure Portal → your Static Web App → Custom domains
2. Click "Add" → Enter `thewoolandwillow.com.au`
3. Azure will display the required DNS records
4. Go to your domain registrar's DNS management panel
5. Add the CNAME, A record, and TXT records as specified
6. Wait for DNS propagation (typically 15 min – 48 hours, usually under 1 hour)
7. Azure automatically provisions a free SSL certificate once DNS validates

### 4.4 DNS Propagation Tips

- Use `dig` or online tools like dnschecker.org to verify propagation
- TTL (Time to Live) affects how fast changes take effect — lower TTL = faster updates
- SSL certificate provisioning happens automatically after DNS validates

---

## Phase 5: Email Integration — Zoho Mail

### 5.1 Why Zoho Mail Free Tier?

- **Free** for up to 5 users / 5 GB storage per user
- Custom domain email (e.g., `hello@thewoolandwillow.com.au`)
- Web interface + mobile app
- IMAP/POP access on paid plans ($1/user/month)
- Calendar, contacts, tasks included

### 5.2 Setup Steps

1. Sign up at **zoho.com.au/mail** (use the free "Mail Lite" plan or Forever Free plan)
2. Add your domain: `thewoolandwillow.com.au`
3. Verify domain ownership via CNAME or TXT record
4. Create email addresses (e.g., `hello@`, `bookings@`, `info@`)
5. Configure the following DNS records at your registrar:

### 5.3 Required DNS Records for Email

| Record Type | Host/Name | Value | Priority | Purpose |
|---|---|---|---|---|
| **MX** | `@` | `mx.zoho.com.au` | 10 | Primary mail server |
| **MX** | `@` | `mx2.zoho.com.au` | 20 | Backup mail server |
| **MX** | `@` | `mx3.zoho.com.au` | 50 | Backup mail server |
| **TXT** | `@` | `v=spf1 include:zoho.com.au ~all` | — | SPF (anti-spam) |
| **CNAME** | `zmail._domainkey` | (Zoho-provided DKIM value) | — | DKIM (email authentication) |
| **TXT** | `_dmarc` | `v=DMARC1; p=none; rua=mailto:...` | — | DMARC (email policy) |

### 5.4 Email Addresses to Create

| Address | Purpose |
|---|---|
| `hello@thewoolandwillow.com.au` | General enquiries, main contact |
| `bookings@thewoolandwillow.com.au` | Booking-specific communication |
| `info@thewoolandwillow.com.au` | Information requests |

---

## Complete DNS Record Summary

Once everything is configured, your DNS zone will look like this:

| Record | Host | Value | Purpose |
|---|---|---|---|
| A | `@` | Azure IP | Website (root domain) |
| CNAME | `www` | `<app>.azurestaticapps.net` | Website (www) |
| TXT | `@` | Azure verification string | Domain ownership |
| MX | `@` | `mx.zoho.com.au` (priority 10) | Email delivery |
| MX | `@` | `mx2.zoho.com.au` (priority 20) | Email backup |
| MX | `@` | `mx3.zoho.com.au` (priority 50) | Email backup |
| TXT | `@` | `v=spf1 include:zoho.com.au ~all` | Email anti-spam |
| CNAME | `zmail._domainkey` | Zoho DKIM value | Email authentication |
| TXT | `_dmarc` | DMARC policy | Email policy |

---

## Tonight's Execution Order

Here's the recommended sequence for tonight's session:

### Step 1: Domain Purchase (~10 min)
- We'll navigate to your chosen registrar and purchase `thewoolandwillow.com.au`
- **Blocker:** You need an active ABN/ACN. Do you have one?

### Step 2: Azure Account Setup (~10 min)
- Create an Azure account at portal.azure.com
- This is a manual step — I'll guide you through it in the browser

### Step 3: Build the Mock App (~30–60 min)
- I'll scaffold and build the React SPA with core pages
- Home, About, Gallery, Packages, Contact, navigation
- Responsive design with Tailwind CSS
- Deliverable: a working local app ready to deploy

### Step 4: Deploy to Azure (~15 min)
- Create a GitHub repo and push the code
- Create Azure Static Web App connected to GitHub
- Verify the app deploys successfully to `*.azurestaticapps.net`

### Step 5: DNS Configuration (~15 min)
- Add custom domain in Azure portal
- Configure DNS records at your registrar
- Wait for propagation + SSL provisioning

### Step 6: Email Setup (~15 min)
- Create Zoho Mail account
- Add domain and verify
- Configure MX, SPF, DKIM, DMARC records
- Create email addresses

---

## Cost Summary

| Item | Cost | Frequency |
|---|---|---|
| Domain (.com.au) | ~A$15–25 | Per year |
| Azure Static Web Apps | **$0** | Free tier |
| Zoho Mail (up to 5 users) | **$0** | Free tier |
| Formspree (contact forms) | **$0** | Free tier (50/month) |
| Auth0 (future client portal) | **$0** | Free tier (7,500 users) |
| GitHub | **$0** | Free for public/private repos |
| SSL Certificate | **$0** | Auto-provisioned by Azure |
| **Total Year 1** | **~A$15–25** | |

---

## Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| No ABN/ACN available | Cannot purchase .com.au | Register ABN (free, instant) or consider .com alternative |
| DNS propagation delays | Site not accessible immediately | Plan for up to 48hr wait; use staging URL in meantime |
| Zoho free tier limitations | IMAP not available, limited storage | Upgrade to $1/user/month if needed later |
| Azure free tier storage limit (250 MB) | Large image galleries may exceed | Optimise images, use external CDN for large assets |
| auDA fee increases | Domain renewal costs rise | Register for 2+ years to lock in current pricing |

---

## Sources

- [.com.au eligibility — Domain Registration AU](https://www.domainregistration.com.au/infocentre/info-center-qd1.php)
- [.com.au Domain Registration Guide — CrazyDomains](https://www.crazydomains.com.au/learn/com-au-domain-registration/)
- [Azure Static Web Apps Pricing](https://azure.microsoft.com/en-us/pricing/details/app-service/static/)
- [Azure Static Web Apps Plans — Microsoft Learn](https://learn.microsoft.com/en-us/azure/static-web-apps/plans)
- [Deploy React to Azure Static Web Apps — Microsoft Learn](https://learn.microsoft.com/en-us/azure/static-web-apps/deploy-react)
- [Zoho Mail Custom Domain Setup](https://www.zoho.com/mail/custom-domain-email.html)
- [Zoho Mail DNS Configuration](https://www.zoho.com/mail/help/adminconsole/configure-email-delivery.html)
- [.com.au Price Comparison — TLD-List](https://tld-list.com/tld/com.au)
- [Cheap .AU Domain Names — OzBargain](https://www.ozbargain.com.au/wiki/cheap_au_domain_names)
