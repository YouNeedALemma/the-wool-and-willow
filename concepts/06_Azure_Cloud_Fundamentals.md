# Azure Cloud Fundamentals for The Wool and Willow

## Why This Matters for Your Project

The Wool and Willow is moving from traditional web hosting to **Azure Cloud**. This decision is foundational because it determines:

- **Cost structure**: How much you'll spend when the React SPA gets 100 guests booking simultaneously vs. 2
- **Reliability**: Whether your site stays up during peak wedding season (September-November in Australia)
- **Scalability**: Whether you pay for infrastructure you use, not infrastructure you own
- **Maintenance burden**: Who manages security patches, backups, and server hardware

This document explains the *why* behind Azure's architecture so you can make informed decisions about your setup, troubleshoot issues confidently, and understand cost implications before they appear on your bill.

---

## Part 1: The Cloud Computing Mental Model

### What "The Cloud" Actually Is

"The cloud" is marketing language for: **Other people's computers in data centres, accessed over the internet.**

**Mental model:**

```
Traditional Hosting:                 Cloud Hosting:
┌─────────────────┐                 ┌──────────────────┐
│ Your office     │                 │ Azure's data     │
│ Your server     │                 │ centre (distant) │
│ Your electricity│                 │ Microsoft manages│
│ Your cooling    │                 │ Shared resources │
│ Your security   │                 │ Pay per use      │
└─────────────────┘                 └──────────────────┘
    You fix it.                         They maintain it.
    You scale it.                       You request capacity.
    You pay upfront.                    You pay for what you use.
```

**Why this matters:** You're renting capacity dynamically instead of buying infrastructure upfront. When 50 guests try to book simultaneously, Azure automatically provisions more processing power. When it's quiet, you pay for almost nothing.

### The IaaS, PaaS, SaaS Spectrum

Azure offers services at three different levels of responsibility. Think of it as a restaurant menu:

```
┌────────────────────────────────────────────────────────┐
│ RESPONSIBILITY PYRAMID (You manage more → less)        │
└────────────────────────────────────────────────────────┘

YOUR RESPONSIBILITY                           VENDOR RESPONSIBILITY
    100%                                               0%

IaaS (Infrastructure):
┌──────────────────────────────────────┐
│ VM, network, storage                 │ ← Azure Virtual Machines
│ You manage: OS, runtime, code, data  │
│ Azure manages: hardware, datacenter  │
└──────────────────────────────────────┘

PaaS (Platform):
┌──────────────────────────────────────┐
│ Runtime, code, data                  │ ← Azure Static Web Apps
│ You manage: code, data               │ ← Azure Functions
│ Azure manages: OS, servers, network  │
└──────────────────────────────────────┘

SaaS (Software):
┌──────────────────────────────────────┐
│ Everything managed                   │ ← Microsoft 365, Office 365
│ You only use it                       │
└──────────────────────────────────────┘
```

**For The Wool and Willow:**
- **Static Web Apps** = PaaS (you upload React code, Azure runs it + handles SSL + CDN + Functions backend)
- **If you needed a custom database** = you'd use Azure SQL (PaaS) or Azure Cosmos DB (PaaS)
- **If you rented a raw server** = that would be IaaS

### Why Cloud vs. Traditional Hosting?

| Factor | Traditional Hosting | Cloud (Azure) |
|--------|-------------------|---------------|
| **Cost model** | Pay monthly, same price always | Pay per use, scales with traffic |
| **Setup time** | 2-4 weeks (order hardware, config) | 5 minutes (click buttons) |
| **Capacity planning** | Guess how big to buy. Buy too big = wasted money. Buy too small = crashes. | Ask for 100 units, pay for 100 units that month. Next month ask for 50. |
| **Geographic reach** | One or two data centre locations | 60+ regions worldwide, automatic failover |
| **Maintenance** | You patch OS, manage security, handle backups | Azure patches, manages certs, backups optional but easy |
| **Scaling traffic spike** | Traffic doubles = site crashes. Recovery takes hours. | Traffic doubles = automatic. You don't notice. Bill is slightly higher. |

---

## Part 2: Azure's Resource Hierarchy

Azure organizes everything in a nested structure. Understanding this hierarchy is crucial because it affects billing, permissions, and organization.

### The Hierarchy Diagram

```mermaid
graph TD
    A["🏢 Azure AD Tenant<br/>(Your entire Azure account identity)<br/>Example: thewoolandwillow.onmicrosoft.com"]
    B["📋 Management Group<br/>(Optional: organize subscriptions)<br/>Example: Production Workloads"]
    C["💳 Subscription<br/>(Billing boundary + quota limit)<br/>Example: Free Tier or MSDN Subscription"]
    D["📁 Resource Group<br/>(Container for related resources)<br/>Example: WeddingVenue-Prod"]
    E["⚙️ Resources<br/>(Individual services you use)"]

    F["Static Web Apps<br/>React SPA hosting"]
    G["Storage Account<br/>Wedding photos, PDFs"]
    H["Azure Functions<br/>Booking backend"]
    I["Key Vault<br/>API keys, secrets"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    E --> I
```

### Each Level Explained

#### 1. **Azure AD Tenant** (Identity Container)

Your Azure AD tenant is your identity container. When you sign up for Azure, you get one tenant automatically.

- **What it is**: A virtual boundary that contains all users, groups, and applications for your organization
- **For The Wool and Willow**: One tenant contains Claire (owner), Alice (admin), and any future bookings staff
- **Why it matters**:
  - All permissions and identities are tied to the tenant
  - Prevents mixing up your Azure with another company's Azure
  - Each person logs in via tenant identity
- **Example identifier**: `thewoolandwillow.onmicrosoft.com`

#### 2. **Management Groups** (Optional Organizational Layer)

Management groups let you organize multiple subscriptions. For a small business like The Wool and Willow, you might not need these.

- **What it is**: A way to group subscriptions for centralized governance
- **When you'd use it**: If you had 10 subscriptions (dev, staging, prod, different projects), you'd group them under "Production Workloads" or "Development"
- **For The Wool and Willow**: Probably skip this initially. You'll have one subscription.
- **Why it matters**: Policies and RBAC (permissions) can be applied at the group level instead of repeating them per subscription

#### 3. **Subscription** (Billing Boundary)

The subscription is where money happens. Each subscription has its own billing, quotas, and Azure credit.

- **What it is**: A billing and quota container. All resources created within a subscription bill to one payment method.
- **For The Wool and Willow**: You have one subscription (the free tier one Microsoft gave you with $200 credit)
- **Why it matters**:
  - Your $200 credit applies to this subscription only
  - When you hit the limit, charges stop (on free tier) or hit your payment method
  - Quotas are per-subscription (e.g., 50 storage accounts max per subscription)
- **Example quotas**: You can have up to 50 storage accounts, 50 virtual networks, etc., per subscription

#### 4. **Resource Group** (Logical Container)

A resource group is a folder that contains related resources. It's purely organizational.

- **What it is**: A logical container. All resources in a group are deleted together, billed together, and managed together.
- **For The Wool and Willow**: You might create: `WeddingVenue-Prod` containing Static Web Apps + Storage + Functions
- **Why it matters**:
  - Deletion: Delete the resource group, everything in it vanishes
  - Permissions: You can give someone access to "all resources in this resource group"
  - Organizational: Keeps related things together
  - Azure suggests one resource group per project/application

#### 5. **Resources** (Individual Services)

These are the actual services you use and pay for.

- **For The Wool and Willow**: Static Web Apps (your React SPA), Functions (booking API), Storage (images), Key Vault (secrets)
- **Each has its own**: Name, location, pricing tier, configuration

### Naming Convention Best Practices

Use a consistent naming scheme so six months from now, you understand what everything is:

```
Format: [company]-[environment]-[resourcetype]-[number]

Examples:
  waw-prod-staticweb-001     (The Static Web App)
  waw-prod-storage-001       (Storage for images)
  waw-prod-function-001      (Functions backend)
  waw-prod-keyvault-001      (Secrets)
  waw-dev-staticweb-001      (Dev version)

Better than:
  my-website
  storage1
  app
  production-backup
```

**Benefits of this approach:**
- **waw** = instantly know it's The Wool and Willow
- **prod/dev** = immediately see environment
- **resourcetype** = know what it does without clicking
- **number** = if you have multiple, distinguish them

---

## Part 3: What Azure Static Web Apps Provisions

When you deploy your React SPA to Azure Static Web Apps, Azure doesn't just "host your HTML and JS." It creates an entire architecture behind the scenes. Understanding this architecture is crucial for debugging and understanding costs.

### The Architecture

```mermaid
graph LR
    A["📱 User's Browser<br/>Guest books venue"]
    B["🌍 Azure Front Door<br/>(CDN + Global Load Balancer)"]
    C["📍 Azure Edge Nodes<br/>(61 locations worldwide)"]
    D["🔐 HTTPS/SSL<br/>(Auto-managed cert)"]
    E["⚙️ Static Web Apps<br/>(Your React code)"]
    F["🔧 Azure Functions<br/>(Booking backend API)"]
    G["💾 Storage Account<br/>(Wedding photos, docs)"]

    A -->|"1. Guest in Sydney"| B
    B -->|"2. Route to nearest edge"| C
    C -->|"3. Encrypted connection"| D
    D -->|"4. Serve React SPA"| E
    E -->|"5. Call API"| F
    F -->|"6. Save booking data"| G
    G -->|"7. Return confirmation"| F
    F -->|"8. Browser renders"| A
```

### Each Component

#### **Azure Front Door (CDN)**
- **What it is**: Content Delivery Network + intelligent routing
- **Why it matters**:
  - When a guest in Sydney visits, they get served from Sydney edge node (fast)
  - When a guest in Melbourne visits, they get Melbourne edge node (fast)
  - Automatic failover if one region fails
- **Cost**: Included in Static Web Apps free tier (massive value)
- **For The Wool and Willow**: Your React SPA is cached globally. Guests always get fast load times regardless of location.

#### **SSL Certificate Management**
- **What it is**: The `https://` encryption for your site
- **Traditional hosting**: You buy a cert ($10-200/year), renew annually, deploy manually
- **Azure Static Web Apps**: Microsoft manages it for free, auto-renews
- **For The Wool and Willow**: Zero effort on SSL. Azure handles it.

#### **Static Content Serving**
- **What it is**: Your React build (HTML, CSS, JS, images)
- **How it works**:
  1. You run `npm run build`
  2. Upload the `/dist` folder to Azure
  3. Azure distributes it to 61 edge nodes worldwide
  4. Users download from nearest edge
- **Cost**: Free on Static Web Apps tier

#### **Azure Functions Backend**
- **What it is**: Serverless compute for your booking API
- **How it works**:
  1. React SPA calls `https://api.thewoolandwillow.com/api/bookings` (from Static Web Apps)
  2. Request hits Azure Functions
  3. Functions processes booking, validates date, checks calendar
  4. Stores in database, returns response
- **Cost**: First 1 million executions/month free, then $0.20 per million
- **Why serverless**: You don't think about servers. Call API, Azure figures out infrastructure.

#### **GitHub Integration**
- **What it is**: Automatic deployment pipeline
- **How it works**:
  1. You push React code to GitHub
  2. Azure detects the push (webhook)
  3. Runs build command (`npm run build`)
  4. Deploys `/dist` to Static Web Apps
  5. Site is live in 2 minutes
- **Cost**: Free
- **For The Wool and Willow**: No manual FTP uploads. Push to GitHub = live site.

### Typical Request Flow for Booking

```
Guest clicks "Book Now"
            ↓
React SPA loads from CDN edge in Sydney (fast, cached)
            ↓
Guest fills form, clicks "Submit"
            ↓
JavaScript calls: POST /api/bookings { date, guests, name, email }
            ↓
Azure Functions receives request
            ↓
Function: "Is this date available?"
  → Query calendar database
  → Check against existing bookings
            ↓
Function: "Send confirmation email"
  → Call SendGrid API with guest email
            ↓
Function: "Log booking"
  → Write to database
            ↓
Return: { success: true, bookingId: "12345" }
            ↓
React displays "Booking confirmed! Confirmation sent to your email"
            ↓
Guest sees instant response (because all 6 steps took < 200ms)
```

---

## Part 4: The Azure Portal — Navigation Guide

The Azure Portal is the web interface where you manage everything. It can be overwhelming. Here's a cheat sheet.

### Key Sections You'll Use

```
Home (dashboard)
    ↓
├─ All Resources
│   └─ See everything you've created
│       └─ Click any resource to configure it
│
├─ Resource Groups
│   └─ waw-prod (your container)
│       └─ See all resources in this group
│
├─ Static Web Apps
│   └─ Your React SPA
│       └─ Deployment status
│       └─ Custom domains
│       └─ Build settings
│
├─ Function Apps
│   └─ Your booking API
│       └─ Monitor invocations
│       └─ View logs
│
├─ Cost Management + Billing
│   └─ See actual spending
│   └─ Set budget alerts
│
└─ Security Center
    └─ Security recommendations
```

### Common Tasks

**"Where is my Static Web App?"**
1. Portal home → Type "Static Web Apps" in search
2. Click the one named something like `waw-prod-staticweb-001`
3. See deployment status, browse deployed site, configure domains

**"How much have I spent?"**
1. Portal home → Type "Cost Management + Billing"
2. Click "Cost analysis"
3. Set date range to "This month"
4. See costs by resource type

**"I need to give Alice access to manage the site"**
1. Click on resource (Static Web App)
2. Left sidebar → "Access Control (IAM)"
3. Click "+ Add" → "Add role assignment"
4. Select role (e.g., "Contributor"), then Alice's email
5. Alice now has permissions

**"What's my Static Web App URL?"**
1. Click Static Web App resource
2. "Overview" tab
3. Look for "URL" field at the top
4. Usually something like: `https://waw-prod-staticweb-001.azurestaticapps.net`

---

## Part 5: Azure Regions and Availability

### What Regions Are

Azure has 60+ regions (data centres) worldwide. Each region is a separate geographical location where Microsoft maintains data centre hardware.

```
Global Azure Regions (Simplified):

Americas:
  • US East (Virginia)
  • US West (California)
  • Canada Central
  • Brazil South

Europe:
  • West Europe (Netherlands)
  • North Europe (Ireland)
  • UK South

Asia:
  • Southeast Asia (Singapore)
  • East Asia (Hong Kong)

Australia:
  • Australia East (Sydney) ← MOST IMPORTANT FOR YOU
  • Australia Southeast (Melbourne)
```

### Why Regions Matter for The Wool and Willow

**Latency (speed) directly affects user experience:**

```
If your Static Web Apps is in US East:
  Guest in Sydney clicks booking form
  → Request travels 15,000 km to Virginia
  → Takes ~200ms one way
  → Form response feels slow

If your Static Web Apps is in Australia East:
  Guest in Sydney clicks booking form
  → Request travels 10 km to Sydney data centre
  → Takes ~5ms
  → Form feels instant
```

**For The Wool and Willow: Deploy to `Australia East` (Sydney)**

- Guests are primarily Australian
- Best latency for Australian users
- No legal data residency issues

### Availability Zones vs. Regions

```
Region = Big container (e.g., "Australia East")
    ├─ Availability Zone 1 (separate building, 1 km away)
    ├─ Availability Zone 2 (separate building, 1 km away)
    └─ Availability Zone 3 (separate building, 1 km away)
```

**Why it matters**: If one zone has a power outage, your site stays up because the other zones take over. Azure Static Web Apps handles this automatically (you don't configure it).

### Choosing Your Region

```mermaid
graph TD
    A["Where are your PRIMARY users?"]
    B{"Australia"}
    C{"Multiple regions"}
    D["Deploy to Australia East<br/>Sydney"]
    E["Use Traffic Manager<br/>Multi-region failover"]

    A --> B
    A --> C
    B --> D
    C --> E
```

**For The Wool and Willow**: Australia East (Sydney). Your guests are Australian, latency matters.

---

## Part 6: Free Tier Boundaries — Detailed Breakdown

The free tier is generous but has limits. Understanding them prevents surprise bills.

### What You Get: $200 Free Credit

Microsoft gives you $200 to spend on Azure services for the first 12 months. Here's what that covers:

```
$200 credit can buy approximately:
  • 12 months of Static Web Apps (free tier) = $0
  • 1,000,000 Azure Functions invocations = ~$20
  • 1 GB of data egress = ~$0.20
  • 100 GB storage = ~$2.30

Conclusion: $200 is MORE than enough for a small wedding venue site
with moderate traffic. You'll likely spend $5-15/month.
```

### Static Web Apps Free Tier

| Feature | Free Tier Limit | Cost If Exceeded |
|---------|-----------------|-----------------|
| **Hosted sites** | 1 | Can't add more on free |
| **Monthly traffic allowance** | Unlimited | Included |
| **TLS/SSL certificates** | Free auto-managed | (included) |
| **Custom domains** | 3 | $5/month per extra |
| **API backend (Functions)** | First 1M invocations free | $0.20 per million after |
| **Geographically distributed** | Yes (61 edge nodes) | (included) |
| **Build/deployment** | GitHub auto-deploy | (included) |

**Plain English:** You get one site with unlimited traffic, 3 custom domains, and 1 million API calls free per month. That's plenty for a wedding venue.

### Azure Functions Free Tier

| Metric | Monthly Limit | What Happens Over |
|--------|---------------|-------------------|
| **Executions** | 1,000,000 | $0.20 per million |
| **Execution time** | 400,000 GB-seconds | $0.000016 per GB-second |
| **Memory** | Up to 1.5 GB | Charged per GB-second |

**Practical translation:**
- If each booking API call takes 100ms and uses 256 MB: ~0.025 GB-seconds per call
- 1 million calls = 25,000 GB-seconds (still free, under 400k limit)
- So you'd need 16 million API calls in a month to hit the execution time limit
- For a wedding venue: impossible to reach

### Storage Account Free Tier

| Feature | Cost |
|---------|------|
| **First 5 GB** | Free |
| **Each GB after** | $0.029 per GB |
| **Data transfer out** | First 1 GB free, then $0.15/GB |

**For The Wool and Willow:** Wedding photos are big. If you store 1000 HD photos (3 MB each = 3 GB), you're free. If you store 500 high-res photos (20 MB each = 10 GB), that's $0.15/month. Negligible.

### Free Trial Timeline

```
Day 1:        Sign up → Get $200 credit, free tier benefits
Months 1-12:  Spend freely up to $200 OR use perpetual free tier services
Month 13:     Credit expires BUT free tier services (Static Web Apps,
              Functions 1M invocations, Storage 5GB) continue forever free
After Month 13: You'll pay for services at normal rates, but it's minimal

For The Wool and Willow: Likely cost after month 13 = $5-10/month
```

### Cost Estimation Table for Your Setup

```
Service                    | Tier     | Estimated Monthly Cost
--------                   | ----     | ----------------------
Static Web Apps            | Free     | $0
Azure Functions            | 1M calls | $0 (free tier)
Storage (10 GB photos)     | Standard | $0.29
Data egress (1 GB/month)   | Standard | $0.15
Custom domain              | (1 incl) | $0
--------                   | TOTAL    | ~$0.44
--------                   |          |
Over 12 months with credit | $200     | Plenty remaining

If you ever hit 10M Function calls/month (massive scaling):
  = $2.00

If you store 100 GB of photos:
  = $2.90

Worst-case realistic scenario (huge scaling):
  = $15/month
```

### Budget Alert Setup (PREVENT Surprises)

1. Azure Portal → "Cost Management + Billing"
2. Click "Budgets"
3. Click "+ Create"
4. Set budget: $25/month
5. Set alert: "Notify when 80% of budget is spent"
6. Receive email if you ever spend $20 in a month

This ensures you never accidentally spend thousands.

---

## Part 7: Azure vs. Alternatives Honest Comparison

You could host your React SPA on several platforms. Here's a realistic comparison:

```mermaid
graph TD
    A["Where to host your React SPA?"]
    A --> B["Static Web Apps<br/>Azure"]
    A --> C["Netlify"]
    A --> D["Vercel"]
    A --> E["AWS Amplify"]
    A --> F["Cloudflare Pages"]

    style B fill:#0078d4,stroke:#333,stroke-width:2px,color:#fff
    style C fill:#00c7b7,stroke:#333,stroke-width:1px
    style D fill:#000,stroke:#333,stroke-width:1px,color:#fff
    style E fill:#FF9900,stroke:#333,stroke-width:1px
    style F fill:#f38020,stroke:#333,stroke-width:1px
```

### Detailed Comparison

| Factor | Static Web Apps | Netlify | Vercel | AWS Amplify | Cloudflare |
|--------|---|---|---|---|---|
| **Free tier** | 1 site, unlimited traffic | 1 site, 100GB/mo | 1 site, unlimited traffic | 1 site, limited invocations | 1 site, unlimited traffic |
| **Cost after free** | ~$0.44/mo (storage only) | $19-99/mo | $20/mo or pay-as-you-go | $0.000015/GB-second | $20/mo or $0.50/invocation |
| **Custom domain** | First 3 free | 1 free after (then $12/yr) | Free | Free | Free |
| **Backend API** | Azure Functions | Netlify Functions | Serverless Functions | Lambda | Workers |
| **API pricing** | 1M calls free, $0.20/M after | 125k calls free, $0.00001289/call | First 100GB free, then $0.50/GB | 1M calls free, $0.0000002/call | Unlimited calls included |
| **Deploy from** | GitHub/GitLab/Azure Repo | GitHub/GitLab/Bitbucket | GitHub/GitLab/Bitbucket | GitHub/CodeCommit | GitHub/GitLab |
| **Build minutes** | Unlimited | 300/month free | 6,000/month free | Included | Unlimited |
| **Australian CDN** | Yes (Sydney edge) | Yes | Yes | Yes | Yes |
| **Learning curve** | Steeper (Azure-specific) | Easiest | Very easy | Steep (AWS ecosystem) | Medium |
| **Best for** | Teams already in Azure | Teams with simple sites | Startups wanting simplicity | Teams in AWS ecosystem | Performance-focused teams |

### Nuanced Take for The Wool and Willow

**Azure Static Web Apps:**
- ✅ Free tier is genuinely free (no credit card needed if you use perpetual free services)
- ✅ Australian servers matter if guests are Australian
- ✅ Good documentation if you have time to learn
- ✅ Integrated with Azure ecosystem (if you later add databases, it's seamless)
- ❌ Portal is more complex than Netlify/Vercel
- ❌ Fewer community templates and examples

**Netlify:**
- ✅ Easiest to use, lowest barrier to entry
- ✅ Great documentation and community
- ✅ Free tier is genuinely useful
- ❌ After free tier, costs escalate faster
- ❌ Australia is supported but not as localized as Azure

**Vercel:**
- ✅ Excellent if you use Next.js framework
- ✅ Very fast, great DX
- ✅ Free tier for hobbyist projects
- ❌ Your React SPA (not Next.js) isn't optimized for Vercel's strengths
- ❌ Pay-as-you-go can surprise you with bills

**AWS Amplify:**
- ✅ Powerful once you learn AWS ecosystem
- ❌ Steeper learning curve than Azure
- ❌ Portal is even more complex
- ❌ Good if you're already in AWS, not a reason to choose it

**Cloudflare Pages:**
- ✅ Excellent performance, global CDN
- ✅ Developer-friendly
- ❌ Newer platform, smaller community
- ❌ Australia support is good but newer

### Recommendation for The Wool and Willow

**Use Azure Static Web Apps because:**
1. You've already signed up for Azure (free credit in hand)
2. Australian users deserve Sydney latency (you get it by default)
3. Free tier covers your entire site indefinitely
4. Backend (Functions) integration is seamless
5. You have time to learn the Azure Portal

**But if you change your mind later:** Migration is easy. Export your code, deploy to Netlify. Takes 30 minutes.

---

## Part 8: Tags and Organization

Tags are metadata labels you add to resources. They help with organization, tracking, and billing.

### Why Tags Matter

```
You have 20 resources in your Azure account.
Tomorrow you ask: "What's my cost breakdown by environment?"
Or: "Which resources are for the wedding site vs. which are for admin tools?"
Or: "Which resources is Alice responsible for?"

Without tags: Manual investigation, confusion, mistakes
With tags: One click in Cost Management = instant breakdown
```

### Recommended Tags for The Wool and Willow

```
Tag Name        | Tag Value           | Purpose
----------------|--------------------|---------
Environment     | prod / dev / test   | Separate costs by environment
Project         | wedding-venue       | Group all wedding site resources
Owner           | claire / alice      | Know who's responsible
CostCenter      | operations          | Billing code for accounting
Department      | IT                  | Organizational tracking
BackupPolicy    | daily / weekly      | Automation (if added later)
Compliance      | pci-dss / gdpr      | Regulatory tracking
```

### How to Apply Tags

1. Click on resource (e.g., Static Web App)
2. Left sidebar → "Tags"
3. Add tags:
   - Name: `Environment` → Value: `prod`
   - Name: `Owner` → Value: `claire`
4. Click "Save"

### Accessing Costs by Tag

1. Portal → Cost Management + Billing
2. Click "Cost analysis"
3. Click "Group by" → Select "Tag"
4. Choose tag name (e.g., "Environment")
5. See costs split: prod=$5/mo, dev=$2/mo

---

## Part 9: Azure CLI Basics

The Azure CLI is a command-line tool for managing Azure without the Portal. Useful for scripting and automation.

### Installation

```bash
# On Mac
brew install azure-cli

# On Windows
# Download from: https://aka.ms/azure-cli

# Verify
az --version
```

### Essential Commands

#### Log In

```bash
az login
# Opens browser, authenticate with your Azure account
# Returns: You are logged in to account: claire@thewoolandwillow.com
```

#### List Resources

```bash
# See all resources
az resource list --output table

# See resources in a specific resource group
az resource list --resource-group waw-prod --output table

# See only Static Web Apps
az staticwebapp list --output table
```

#### Create Resource Group

```bash
az group create \
  --name waw-prod \
  --location australiaeast
```

#### Deploy Static Web App (CI/CD Alternative)

```bash
# If you weren't using GitHub auto-deploy, you could deploy manually
az staticwebapp deployment environment create \
  --environment-name preview \
  --resource-group waw-prod \
  --name waw-prod-staticweb-001
```

#### View Costs from CLI

```bash
# Query spending (more detailed than Portal)
az consumption usage list --query [].properties.usageStart --output table
```

### When You'd Use CLI vs. Portal

| Task | Portal | CLI |
|------|--------|-----|
| Create new resource | ✅ Easier | Less intuitive |
| Check resource status | ✅ Visual | Works, but less friendly |
| Deploy code | ❌ No | ✅ Scriptable |
| Delete resources | ✅ Clear UX | Risky (easy to typo) |
| Set up automation | ❌ No | ✅ Yes |
| One-off configurations | ✅ Portal | ❌ CLI overkill |

---

## Part 10: Scaling Path — What Happens When You Grow

The Wool and Willow starts small (5-10 bookings/month) but dreams big (100+ bookings during peak season). Here's how Azure scales with you.

### Current Architecture (Month 1)

```
React SPA (Static Web Apps)
    ↓
Azure Functions (Booking API, 1M calls free)
    ↓
Database (TBD, maybe just email for now)
    ↓
Cost: ~$0.44/month (storage only)
```

### Scaling Scenario 1: More Bookings (Month 12)

```
Current: 100 bookings/month
Target:  1,000 bookings/month (10x growth)

What breaks?
  • Functions: 1,000 bookings × 5 API calls each = 5,000 calls/month ✅ Still free
  • Storage: Still negligible
  • Database: Need to upgrade from "email storage" to actual database

Action:
  • Add Azure SQL Database or Cosmos DB
  • Cost: ~$10-30/month for small database
  • Everything else scales automatically
```

### Scaling Scenario 2: Geographic Expansion (Year 2)

```
Current: Only Australian guests
Target:  Also US guests wanting Australian weddings

What changes?
  • Guests from US, Europe expect fast load times
  • Azure Front Door already serves from 61 regions
  • Nothing changes on your side!

Cost impact: Minimal (maybe +$2/month for extra egress)
```

### Scaling Scenario 3: Complex Workflows (Year 3)

```
Current: Simple booking → Email confirmation
Target:  Booking → Email + SMS + Auto-rescind if not paid → Invoice generation →
         Calendar sync → Vendor notifications → Photos delivery

What changes?
  • Functions become more complex
  • May split into multiple Functions
  • Add Service Bus for queuing/notifications
  • May add Logic Apps for workflow automation

Estimated cost: $50-100/month (still very cheap)
```

### Pricing Progression as You Grow

```
Stage              | Traffic    | Cost/Month | Bottleneck
-------------------|------------|------------|----------------
Startup (now)      | 5-10/mo    | $0.44      | Learning
Growing (year 1)   | 100-500/mo | $10-20     | Database design
Established (year 2)| 1000+/mo   | $30-50     | API optimization
Mature (year 3+)   | 5000+/mo   | $50-200    | Advanced features

Key insight: You never hit an upper limit. Just pay more as you grow.
```

### Upgrades You Might Make

| When | Upgrade | Cost Impact |
|------|---------|-------------|
| Traffic spikes | Nothing (auto-scales) | Already billed per-use |
| Need backups | Add Azure Backup | +$5/month |
| Need analytics | Add Application Insights | +$10-30/month |
| Need real-time features | Add Azure SignalR | +$5-30/month |
| Need email at scale | Integrate SendGrid/Twilio | +$10-50/month |

**Bottom line:** Azure scales with you automatically. You only add/pay for services you actually need.

---

## Part 11: Security Basics

Security might sound complex, but Azure abstracts most of it away. Here are the key concepts.

### Azure's Security Layers

```
┌─────────────────────────────────────────┐
│ Your Responsibility Layer               │
├─────────────────────────────────────────┤
│ • API authentication (is the requester  │
│   actually a guest, not a hacker?)      │
│ • Data validation (is the booking date  │
│   actually valid?)                      │
│ • Secrets storage (API keys, passwords) │
├─────────────────────────────────────────┤
│ Azure's Responsibility Layer            │
├─────────────────────────────────────────┤
│ • HTTPS encryption (in transit)         │
│ • Certificate management (auto-renewal) │
│ • DDoS protection (stop massive attacks)│
│ • Physical security (locked data centres│
│ • Hardware security (encrypted drives)  │
└─────────────────────────────────────────┘
```

### RBAC: Role-Based Access Control

RBAC means: Give people exactly the permissions they need, nothing more.

**Roles Azure Offers:**

| Role | Permissions | Use For |
|------|-------------|---------|
| **Owner** | Full access, can delete everything | Claire (you) |
| **Contributor** | Create, modify resources, can't manage access | Alice (admin staff) |
| **Reader** | View everything, can't change anything | Interns (view-only) |
| **Custom roles** | You define what access people get | Advanced teams |

**How to assign:**
1. Portal → Click resource
2. "Access Control (IAM)" → "+ Add role assignment"
3. Select role, then person's email
4. Save

### Secrets Management with Key Vault

Secrets = API keys, database passwords, SendGrid tokens. Never put these in code!

**The wrong way:**
```javascript
// ❌ NEVER DO THIS
const apiKey = "sk_live_51234567890abcdef";  // Visible in code
const dbPassword = "P@ssw0rd123";             // In GitHub!
```

**The right way:**
```
1. Go to Azure Key Vault
2. Create secret: name="SendGrid-API-Key", value="actual_key_here"
3. In your Functions code:
   - Request the secret from Key Vault
   - Use it, discard it
   - Secret never appears in code
```

**Benefits:**
- ✅ Secrets stay hidden
- ✅ Can rotate secrets without redeploying code
- ✅ Audit trail (who accessed this secret and when)
- ✅ Integrates with Functions automatically

### Managed Identity

Managed identity = Azure vouches for your code's identity, so you don't hardcode credentials.

```
Normal way:
  Your code → "Here's my username: functions@thewoolandwillow.com"
             → "Here's my password: ..." ❌ Risky, passwords leak

Managed identity:
  Azure → "I vouch for this code. Trust it."
  Your code → "I need to access Key Vault"
  Key Vault → "Azure vouched for you, you're in" ✅ Safe
```

**For The Wool and Willow:**
- Functions already have managed identity enabled
- You don't configure it, it just works
- Maximum security with zero effort

### Data in Transit vs. At Rest

```
Data in transit = Moving across internet
  • Problem: Hackers could intercept
  • Solution: HTTPS encryption (Azure handles)
  • For The Wool and Willow: ✅ Automatic

Data at rest = Sitting in storage
  • Problem: If someone accesses the hard drive, they see data
  • Solution: Encryption (Azure handles for free)
  • For The Wool and Willow: ✅ Default enabled
```

### Security Recommendations (Portal)

Azure Security Center gives you suggestions. In Portal:
1. Search "Security Center"
2. Click "Security recommendations"
3. Review suggestions (most are auto-fixed)

For The Wool and Willow, typical recommendations:
- ✅ "Enable MFA on accounts" (do this)
- ✅ "Use Key Vault for secrets" (you'll do this)
- ✅ "Enable encryption" (already on)

---

## Part 12: Troubleshooting — What To Do If Things Go Wrong

### Scenario 1: Static Web App Shows 404 Error

**Symptoms:** Guest visits site, sees "The page cannot be found"

**Causes and Fixes:**

```
1. Site not deployed yet?
   Check: Portal → Static Web Apps → "GitHub Actions" tab
   Look for: Green checkmark ✅ = deployed, Red X ❌ = failed

   If failed:
   → Click the failed deployment
   → See error message (usually: syntax error in build)
   → Fix code, push to GitHub
   → Auto-redeploy in 2 minutes

2. Wrong URL?
   Real URL: https://waw-prod-staticweb-001.azurestaticapps.net
   Not: http:// (missing S)
   Not: .com (wrong extension)

   Check: Portal → Static Web Apps → Overview → URL field

3. Custom domain not working?
   Portal → Static Web Apps → Custom domains
   Check: Status = "Active" (if "Pending", DNS hasn't propagated yet, wait 24h)

4. Deep link returns 404?
   React SPA routes like /bookings/12345 need special config
   Fix: Portal → Static Web Apps → Configuration
   Add route fallback to index.html
```

### Scenario 2: Function Times Out (API Very Slow)

**Symptoms:** Guest clicks "Submit booking", waits 30 seconds, times out

**Causes and Fixes:**

```
1. Function taking too long?
   Check: Portal → Function App → Functions → Click function
   → "Monitor" tab → See execution duration

   If > 5 seconds:
   → Code has a performance problem
   → Check for: slow database queries, external API calls

   Example fix:
   ❌ Looping through 100,000 records in memory
   ✅ Database query that filters to 10 records

2. Function doesn't exist?
   Guest hits /api/bookings endpoint
   You haven't created that function yet

   Fix: Create Azure Function with route trigger: /api/bookings

3. Authentication issue?
   Guest is calling API without authentication
   Function requires authentication

   Fix: Remove auth requirement for public endpoints
   (Or implement JWT tokens)

4. Cold start issue?
   First request to Function takes 3-5 seconds (Azure waking it up)
   Subsequent requests are instant

   Fix: Nothing (pay-as-you-go serverless has cold starts)
```

### Scenario 3: Bill Higher Than Expected

**Symptoms:** Next month Azure bill is $150 instead of expected $5

**Causes and Fixes:**

```
1. You hit Function execution limit?
   1M executions per month = free
   If you have 10M executions = $2 cost

   Check: Portal → Cost Management → Cost analysis
   Filter by: Static Web Apps, Functions
   See: "Functions" using most of budget?

   Cause: Probably a bug calling API in a loop
   Example: Booking page hitting /api/check-date 100x per second

   Fix: Debug why API is called so often, fix code

2. You enabled something expensive?
   Database, backup, monitoring = sudden costs

   Check: Cost Management → see what resource caused the spike

   Common culprits:
   • Azure SQL Database (Standard tier = $15-100/month)
   • Application Insights (retention = $2-30/month)
   • Backup Service (= $5-20/month)

3. Scaling consumed more resources?
   During peak season, CDN egress increased
   Or: Database auto-scaled due to load

   This is expected and correct (you're using more, paying more)

   Fix: If unexpected, optimize performance to reduce resource use

4. You uploaded massive data?
   500 GB of photos = $15/month storage
   1000 GB = $30/month

   Check: Portal → Storage Account → Storage Explorer
   See: What's taking up space?

   Fix: Delete old backups, compress archives
```

### Scenario 4: Can't Log Into Azure Portal

**Symptoms:** Click "Sign in", credentials don't work

**Causes and Fixes:**

```
1. Wrong password?
   Click "Forgot password" → Email instructions

2. MFA (multi-factor authentication) required?
   Portal asks for second factor (authenticator app, SMS)

   If you don't have it configured:
   → Use backup codes from setup
   → Or contact Azure support

3. Wrong account?
   You set up Azure with claire@gmail.com
   But trying to log in with claire@thewoolandwillow.com

   Fix: Use correct email

4. Account locked?
   After 5 failed password attempts, account locks for 15 minutes

   Fix: Wait 15 minutes, try again
```

### Scenario 5: GitHub Deployment Keeps Failing

**Symptoms:** Push code to GitHub, GitHub Action errors instead of deploying

**Causes and Fixes:**

```
1. Build error (most common)?
   Error message: "npm ERR! syntax error in package.json"

   Check: Your package.json file is valid JSON
   Fix: Correct the syntax, commit, push again

   Other build errors:
   • Missing dependency → run npm install
   • TypeScript compilation error → fix types
   • Incompatible Node version → check .nvmrc file

2. Wrong build output directory?
   Azure looking for /dist but your build creates /build

   Check: Portal → Static Web Apps → Build
   Look for: "App location" and "Output location"

   Fix: Change to correct paths

3. Authentication issue?
   GitHub can't push to Azure (token expired)

   Check: Portal → Static Web Apps → Disconnect repository
   Then: Reconnect repository
   This generates new auth token

4. Deployment stuck?
   Says "Deploying" for 30+ minutes, never finishes

   Fix: Refresh portal page, check if it's actually done
   If actually stuck, click "Disconnect" and reconnect
```

### How to Find Error Messages

When something breaks, error messages help debug:

1. **Portal → Static Web Apps:**
   - Click "GitHub Actions" tab
   - See recent deployments
   - Click failed one → Full error message

2. **Portal → Function App:**
   - Click function name
   - Click "Monitor" tab
   - See error logs from last 24 hours
   - Click "Logs" for streaming output

3. **Browser Console:**
   - Guest's browser sees error
   - Press F12 → "Console" tab
   - See JavaScript errors

4. **Azure CLI:**
   ```bash
   # See recent deployments
   az staticwebapp deployment list --resource-group waw-prod

   # Stream live logs
   az webapp log tail --resource-group waw-prod \
     --name waw-prod-staticweb-001
   ```

---

## Part 13: Key Takeaways

### What You've Learned

1. **The Cloud**: Other people's computers. You pay for what you use, not what you own.

2. **Azure Hierarchy**: Tenant → Management Groups → Subscription → Resource Groups → Resources. Each level matters for organization and billing.

3. **Static Web Apps Architecture**: React SPA + CDN (global fast delivery) + Functions (API backend) + SSL (automatic). You're not just hosting a website; you're getting infrastructure.

4. **Free Tier**: $200 credit + 12 months of free services. You can run The Wool and Willow for under $1/month indefinitely.

5. **Regions**: Australia East (Sydney) is best for your Australian guests. Lower latency = better UX.

6. **Scaling**: Everything scales automatically as your business grows. You never hit a hard limit, just higher bills if needed.

7. **Security**: Azure handles most of it. Use RBAC, Key Vault, and managed identity. Don't put secrets in code.

8. **Cost Management**: Set budget alerts so $200 bills never surprise you. Monitor regularly.

9. **Alternatives**: Netlify and Vercel are easier to learn, but Azure is fine (and you already have the credit).

10. **When Things Break**: Check GitHub Actions logs, Azure Portal error messages, and browser console. Most issues are fixable in 5 minutes.

### Next Steps for The Wool and Willow

| Week | Action | Time |
|------|--------|------|
| This week | Finish this doc, explore Portal for 30 min | 30 min |
| Next week | Deploy first Static Web App via GitHub | 1 hour |
| Week 3 | Create first Azure Function for bookings API | 2 hours |
| Week 4 | Set up budget alerts and cost monitoring | 15 min |
| Week 5 | Go live! Guests can book online | 0 min |

### Questions to Ask Yourself Before Going Live

- [ ] Can guests book via the form?
- [ ] Do you receive booking confirmation emails?
- [ ] Is the site fast (under 2 seconds to load)?
- [ ] Are you comfortable with the Azure costs (~$0.44/month)?
- [ ] Have you set up a budget alert at $25/month?
- [ ] Does Alice have access to the Portal (Contributor role)?
- [ ] Are secrets stored in Key Vault, not in code?

---

## Final Thought

Azure might seem overwhelming, but you don't need to understand everything. You need to understand:

1. **Where your code lives** (Static Web Apps)
2. **How to check costs** (Cost Management + Billing)
3. **How to fix problems** (Portal logs, GitHub Actions)
4. **How to scale when needed** (Add services as required)

Everything else is optional. Start simple, add complexity as your business grows.

The Wool and Willow is in excellent hands with Azure. Guests will get fast, reliable booking experience, and you'll get affordable, scalable infrastructure.

Good luck!
