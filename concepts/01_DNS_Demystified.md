# DNS Demystified: A Deep Dive for The Wool and Willow

## Why This Matters for Your Project

You're launching **thewoolandwillow.com.au** and need to understand the invisible infrastructure that makes everything work. Here's the real stakes:

- **Your website disappears from the internet** if DNS isn't configured correctly — not because your React SPA goes down, but because the world can't find your Azure server
- **Your email doesn't arrive** if your MX records are wrong — customers trying to reach you via the contact form get bounced
- **SSL certificates fail** if your domain's DNS setup doesn't validate correctly
- **Azure deployment breaks** if your CNAME records point to the wrong endpoint
- **Zoho Mail integration fails** if TXT records for SPF and DKIM aren't in place

DNS is the **address book of the internet**. Without it working, you have a beautiful website that no one can reach and email that doesn't exist. This document walks you through exactly how it works, how to configure it for your setup, and how to troubleshoot when things go sideways.

---

## Part 1: How DNS Actually Works

### The Journey: From Browser to IP Address

When someone visits `https://thewoolandwillow.com.au`, their browser needs to find the actual IP address of your server. This isn't magic — it's a carefully choreographed lookup chain. Let's trace the full journey:

```mermaid
sequenceDiagram
    participant User as Visitor's Browser
    participant LRC as Local Recursive Resolver<br/>(ISP or public DNS)
    participant Root as Root Nameserver
    participant TLD as .au TLD Nameserver
    participant Auth as Authoritative Nameserver<br/>(Your registrar)
    participant Azure as Your Azure Server<br/>(20.51.x.x)

    User->>LRC: What's the IP for thewoolandwillow.com.au?
    LRC->>Root: I don't know. Do you?
    Root->>LRC: I don't have it, ask the .au TLD server
    Root->>LRC: (Returns .au TLD server address)

    LRC->>TLD: What's the IP for thewoolandwillow.com.au?
    TLD->>LRC: I don't have it, ask the authoritative<br/>nameserver for thewoolandwillow.com.au
    TLD->>LRC: (Returns authoritative nameserver address)

    LRC->>Auth: What's the IP for thewoolandwillow.com.au?
    Auth->>LRC: It's 20.51.X.X (CNAME to Azure)
    Auth->>LRC: (Returns Azure endpoint IP)

    LRC->>User: The IP is 20.51.X.X
    User->>Azure: GET / (sends HTTP request)
    Azure->>User: Your website loads!
```

**What's critical to understand:** Each step is a separate question to a different server. The browser doesn't query multiple servers directly — the **local recursive resolver** (usually your ISP's DNS server or a public one like 1.1.1.1) does the legwork.

### The Three Players

**1. Recursive Resolver** — Usually your ISP or Google's 8.8.8.8 / Cloudflare's 1.1.1.1
- Receives questions from your browser
- Has a cache of recently-looked-up domains
- Asks other servers on your behalf when it doesn't know the answer
- Returns the final answer to your browser

**2. Root Nameservers** — 13 clusters worldwide maintained by organizations like VeriSign
- Know where every top-level domain (.com, .au, .org, etc.) is hosted
- They never hold the actual IP address for domains
- They always say "ask the TLD server" and point you to it

**3. Authoritative Nameservers** — YOUR domain's actual servers (at your registrar or DNS provider)
- Hold the **source of truth** for your domain
- Contain the A, AAAA, CNAME, MX, TXT, and other records
- Have the actual IP addresses and instructions for how traffic should be routed

### Why "Propagation" is a Misnomer (This Matters!)

**You'll hear:** "DNS changes take 24-48 hours to propagate."

**What's really happening:** DNS doesn't propagate. It **expires and gets refreshed.**

When a DNS record is looked up, the recursive resolver **caches** it for a period called the **TTL (Time To Live)**, measured in seconds. Here's the reality:

- You change a DNS record in your control panel
- **Authoritative nameservers update immediately** (usually within seconds)
- BUT: anyone who looked up that record in the last few minutes has a **cached copy** on their recursive resolver
- That cached copy doesn't disappear until the **TTL expires**
- Once the cache expires, the next lookup gets the fresh record

**Example:** If your TTL is 3600 seconds (1 hour), and someone looked up your domain at 2:00 PM:
- Their resolver caches your IP until 3:00 PM
- You change the DNS record at 2:30 PM
- Their resolver still gives them the old IP until 3:00 PM
- At 3:01 PM, they suddenly get the new IP

This is why you should **lower TTL before major changes** (set to 300 seconds or 5 minutes) and raise it back after (to 3600 or higher) to reduce lookups.

---

## Part 2: DNS Record Types Explained

Your domain needs several different types of records for different jobs. Here's what each does:

### A Record (Address Record)

**What it does:** Maps a domain name to an IPv4 address (32-bit, like 20.51.23.45)

**When you'd use it:** Pointing your domain to a server with a fixed IPv4 address

**For thewoolandwillow.com.au:** You could point directly to Azure Static Web Apps (if they provided a direct IPv4 address), but Azure prefers CNAME records instead

```
thewoolandwillow.com.au  A  20.51.23.45
```

**Real-world note:** A records are rigid. If your server's IP changes, your DNS breaks. This is why CNAME records (which point to other domains) are preferred — the CNAME points to Azure's load balancer, which Azure manages internally.

### AAAA Record (IPv6 Address Record)

**What it does:** Maps a domain to an IPv6 address (128-bit, like 2001:0db8:85a3:0000:0000:8a2e:0370:7334)

**When you'd use it:** Modern internet infrastructure, supporting IPv6-only clients

**For thewoolandwillow.com.au:** Azure Static Web Apps supports IPv6. You might have both:

```
thewoolandwillow.com.au  A     20.51.23.45
thewoolandwillow.com.au  AAAA  2001:0db8:85a3::8a2e:0370:7334
```

**Current status:** Many websites still skip AAAA records. It's becoming mandatory for future compatibility, but not yet critical for most businesses.

### CNAME Record (Canonical Name)

**What it does:** Creates an alias — points one domain name to another domain name (not an IP)

**When you'd use it:** When you want to point to a service that manages its own IP addresses, like a CDN, load balancer, or PaaS provider

**For thewoolandwillow.com.au to Azure Static Web Apps:**

```
thewoolandwillow.com.au  CNAME  thewoolandwillow.azurestaticapps.net
```

This says: "When someone asks for the IP of thewoolandwillow.com.au, look up thewoolandwillow.azurestaticapps.net instead and use that IP."

**Critical rule:** You can **never** use CNAME for the root domain and other records simultaneously.

❌ **This is invalid:**
```
thewoolandwillow.com.au        CNAME  thewoolandwillow.azurestaticapps.net
thewoolandwillow.com.au        MX     mail.zoho.com
```

✅ **This is what you actually do:**
```
thewoolandwillow.com.au        A      20.51.23.45  (or ALIAS record)
www.thewoolandwillow.com.au    CNAME  thewoolandwillow.azurestaticapps.net
thewoolandwillow.com.au        MX     mx.zoho.com
```

(Some registrars offer "ALIAS" records which are like CNAME but allowed at the root domain)

### MX Record (Mail Exchange)

**What it does:** Tells the world which server handles email for your domain

**When you'd use it:** Setting up email for your domain

**For thewoolandwillow.com.au with Zoho Mail:**

```
thewoolandwillow.com.au  MX  10  mx.zoho.com
thewoolandwillow.com.au  MX  20  mx2.zoho.com
thewoolandwillow.com.au  MX  30  mx3.zoho.com
```

**The priority number matters:** 10 is tried first, then 20, then 30. If mx.zoho.com is down, mail servers automatically try mx2.zoho.com. This provides redundancy.

**How email works:** When someone sends mail to info@thewoolandwillow.com.au:
1. Their mail server looks up the MX record for thewoolandwillow.com.au
2. Finds mx.zoho.com (priority 10)
3. Looks up the IP address of mx.zoho.com
4. Connects and delivers your mail there

### TXT Record (Text Record)

**What it does:** Stores arbitrary text data. Used for authentication and verification.

**When you'd use it:** SPF, DKIM, DMARC (email authentication), domain verification, SSL certificates

**For thewoolandwillow.com.au:**

**SPF (Sender Policy Framework)** — Prevents email spoofing:
```
thewoolandwillow.com.au  TXT  v=spf1 include:zoho.com ~all
```

This says: "Only Zoho's mail servers are allowed to send email from this domain. Soft-fail anyone else (~all means warn, not block)."

**DKIM (DomainKeys Identified Mail)** — Digitally signs your emails:
```
default._domainkey.thewoolandwillow.com.au  TXT  v=DKIM1; k=rsa; p=MIGfMA0...
```

This is a cryptographic signature that proves the email came from you, not someone spoofing you.

**DMARC (Domain-based Message Authentication)** — Policy for how recipients should handle failed authentication:
```
_dmarc.thewoolandwillow.com.au  TXT  v=DMARC1; p=quarantine; rua=mailto:dmarc@thewoolandwillow.com.au
```

### NS Record (Nameserver)

**What it does:** Points to which nameservers hold your domain's DNS records

**For thewoolandwillow.com.au:** You generally don't edit these directly. Your registrar sets them when you register your domain.

Example (if you use a specific DNS provider):
```
thewoolandwillow.com.au  NS  ns1.dnsservice.com
thewoolandwillow.com.au  NS  ns2.dnsservice.com
```

**How it works:** When someone queries your domain, the root server says "Ask these nameservers" and points to your NS records. The root gets this information from your domain's NS records.

### SOA Record (Start of Authority)

**What it does:** Contains metadata about your zone (the collection of all your domain's DNS records)

**For thewoolandwillow.com.au:**
```
thewoolandwillow.com.au  SOA  ns1.registrar.com.au hostmaster.registrar.com.au 2024030301 10800 3600 604800 3600
```

Breaking this down:
- `ns1.registrar.com.au` — Primary nameserver
- `hostmaster@registrar.com.au` — Contact email for DNS issues
- `2024030301` — Serial number (incremented when you make changes; tells secondary servers to sync)
- `10800` — Refresh interval (secondary servers re-check every 3 hours)
- `3600` — Retry interval (if refresh fails, retry in 1 hour)
- `604800` — Expire interval (secondary data expires after 7 days without sync)
- `3600` — Minimum TTL (negative caching — how long to cache "doesn't exist" answers)

**You rarely need to touch this.** Your registrar manages it automatically.

### Quick Reference Table

| Record | Purpose | Example |
|--------|---------|---------|
| **A** | IPv4 address | `20.51.23.45` |
| **AAAA** | IPv6 address | `2001:0db8:85a3::8a2e` |
| **CNAME** | Alias to another domain | `azurestaticapps.net` |
| **MX** | Mail server | `mx.zoho.com` (priority 10) |
| **TXT** | Text data (SPF, DKIM, DMARC) | `v=spf1 include:zoho.com ~all` |
| **NS** | Nameserver location | `ns1.registrar.com` |
| **SOA** | Zone authority metadata | (Managed automatically) |

---

## Part 3: TTL (Time To Live) Deep Dive

### What TTL Actually Is

**TTL = how long (in seconds) a DNS answer is cached before being re-queried**

When a recursive resolver answers a DNS question, it caches that answer for the TTL duration. After the TTL expires, the next query goes back to the authoritative nameserver to get a fresh answer.

```
Time    Event
----    -----
2:00 PM Browser asks resolver: "What's the IP for thewoolandwillow.com.au?"
        Resolver queries authoritative nameserver
        Authoritative returns: 20.51.23.45, TTL=3600
        Resolver caches this for 3600 seconds
        Resolver tells browser: 20.51.23.45

2:30 PM You change the DNS record to 20.51.50.50
        Authoritative nameserver is updated immediately
        BUT: that resolver still has 20.51.23.45 cached until 3:00 PM
        Browser still gets 20.51.23.45 from cached resolver

3:00 PM TTL expires
        Next query from resolver goes to authoritative nameserver
        Authoritative returns new IP: 20.51.50.50
        Everyone now gets the new IP
```

### TTL Strategies

**Before a planned DNS change:**
```
1 week before: Lower TTL to 300 seconds (5 minutes)
   → This ensures cached copies expire quickly
   → More load on your nameservers, but necessary for quick propagation

At change time: Make your DNS updates
   → Changes take effect immediately on authoritative server
   → But cached copies won't disappear for up to 5 minutes

After change is stable: Raise TTL back to 3600+ seconds
   → Reduces query load on nameservers
   → Saves bandwidth for the world's DNS resolvers
```

**Default TTL settings:**
- **Development/testing:** 300 seconds (5 minutes) — changes take effect quickly
- **Production:** 3600 seconds (1 hour) — good balance of speed and efficiency
- **Large-scale services:** 86400 seconds (24 hours) — minimal query load

### Why Lower TTL Before Changes?

Every DNS lookup query travels:
- From browser to resolver
- From resolver to your authoritative nameserver
- Back through the chain

With millions of visitors to your wedding venue website, lowering TTL from 3600 to 300 seconds means **12x more DNS queries** for 1 week. This seems wasteful, but it's the cost of quick cutover time.

For The Wool and Willow's initial launch, temporary increased query load is worth ensuring that your new domain resolves correctly for all visitors within minutes, not hours.

---

## Part 4: The Wool and Willow's Complete DNS Setup

### Your Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    thewoolandwillow.com.au                  │
│                                                              │
│  ┌───────────────────────────┬────────────────────────────┐ │
│  │      Website Traffic      │      Email Traffic         │ │
│  └───────────────────────────┴────────────────────────────┘ │
│           │                                    │             │
│           ▼                                    ▼             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  CNAME: thewoolandwillow.azurestaticapps.net      │    │
│  │  (Points to Azure Static Web Apps)                │    │
│  └─────────────────────────────────────────────────────┘    │
│           │                                    │             │
│           ▼                                    ▼             │
│  ┌─────────────────────────┐    ┌──────────────────────┐   │
│  │   Azure Static Web Apps │    │   Zoho Mail Servers  │   │
│  │   (Your React SPA)      │    │  (Email hosting)     │   │
│  │   20.51.X.X IP address  │    │  (MX records)        │   │
│  └─────────────────────────┘    └──────────────────────┘   │
│           │                                    │             │
│           ▼                                    ▼             │
│  Serves thewoolandwillow.     Handles info@thewoolandwillow.
│  com.au on HTTPS                com.au email
│  (React SPA loads here)          (customer inquiries arrive)
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Complete Zone File

Here's what your complete DNS zone file will look like when fully configured:

```
; THE WOOL AND WILLOW - Complete DNS Configuration
; Domain: thewoolandwillow.com.au
; Last Updated: 2026-03-03

; Root domain - points to Azure Static Web Apps
thewoolandwillow.com.au.     3600  IN  CNAME  thewoolandwillow.azurestaticapps.net.

; Subdomains
www.thewoolandwillow.com.au. 3600  IN  CNAME  thewoolandwillow.azurestaticapps.net.

; Mail Exchange Records - Zoho Mail (primary, secondary, tertiary)
thewoolandwillow.com.au.     3600  IN  MX  10  mx.zoho.com.
thewoolandwillow.com.au.     3600  IN  MX  20  mx2.zoho.com.
thewoolandwillow.com.au.     3600  IN  MX  30  mx3.zoho.com.

; SPF Record - Allows Zoho to send email on behalf of your domain
thewoolandwillow.com.au.     3600  IN  TXT  "v=spf1 include:zoho.com ~all"

; DKIM Record - Digital signature for emails (provided by Zoho)
default._domainkey.thewoolandwillow.com.au. 3600  IN  TXT  "v=DKIM1; k=rsa; p=MIGfMA0BgkqhkiG9w0BAQEFAANCAQDxxxxxxx..."

; DMARC Record - Policy for email authentication failures
_dmarc.thewoolandwillow.com.au. 3600  IN  TXT  "v=DMARC1; p=quarantine; rua=mailto:postmaster@thewoolandwillow.com.au"

; (Optional) IPv6 support if Azure enables it
; thewoolandwillow.com.au.     3600  IN  AAAA  2001:0db8:85a3::8a2e

; Nameserver records (set by registrar - you usually don't edit these)
; thewoolandwillow.com.au.     86400 IN  NS  ns1.registrar.com.au.
; thewoolandwillow.com.au.     86400 IN  NS  ns2.registrar.com.au.

; SOA record (managed by registrar)
; thewoolandwillow.com.au. 86400 IN SOA ns1.registrar.com.au. hostmaster.registrar.com.au. ...
```

### Breaking Down Each Record

**Root CNAME to Azure:**
```
thewoolandwillow.com.au. 3600 IN CNAME thewoolandwillow.azurestaticapps.net.
```
- Every visitor going to thewoolandwillow.com.au gets sent to Azure's server
- TTL of 3600 seconds (1 hour) is standard for stable services
- The trailing dot (.) means FQDN (Fully Qualified Domain Name) — necessary in zone files

**WWW Subdomain:**
```
www.thewoolandwillow.com.au. 3600 IN CNAME thewoolandwillow.azurestaticapps.net.
```
- Someone typing `www.thewoolandwillow.com.au` gets the same Azure server
- Without this, they'd get a "domain not found" error
- Some registrars auto-create this; others require manual entry

**MX Records (3 for redundancy):**
```
thewoolandwillow.com.au. 3600 IN MX 10 mx.zoho.com.
thewoolandwillow.com.au. 3600 IN MX 20 mx2.zoho.com.
thewoolandwillow.com.au. 3600 IN MX 30 mx3.zoho.com.
```
- Priority 10 is primary; mail servers try here first
- If mx.zoho.com is unreachable, they try mx2.zoho.com (priority 20)
- And then mx3.zoho.com (priority 30) if both above fail
- Zoho provides these addresses when you set up your account

**SPF Record (Zoho configuration):**
```
thewoolandwillow.com.au. 3600 IN TXT "v=spf1 include:zoho.com ~all"
```
- `v=spf1` = SPF version 1
- `include:zoho.com` = Trust all IP addresses that zoho.com authorizes
- `~all` = Soft-fail (warn, don't reject) for any other sender
- This prevents email spoofing: only Zoho can send from your domain

**DKIM Record (Zoho provides this):**
```
default._domainkey.thewoolandwillow.com.au. 3600 IN TXT "v=DKIM1; k=rsa; p=MIGfMA0..."
```
- `_domainkey` subdomain holds DKIM keys
- `default` is the key selector (which key is this?)
- `v=DKIM1` = DKIM version 1
- `k=rsa` = RSA cryptography
- `p=MIGfMA0...` = Your public key (very long string provided by Zoho)
- This cryptographically signs every email you send

**DMARC Record:**
```
_dmarc.thewoolandwillow.com.au. 3600 IN TXT "v=DMARC1; p=quarantine; rua=..."
```
- `p=quarantine` = If SPF or DKIM fails, put the email in spam (don't reject outright)
- `rua=mailto:...` = Send DMARC reports to this address so you know what's happening

---

## Part 5: Debugging DNS with Real Commands

When something isn't working, you need to see what's actually happening. Here's how to use real DNS tools.

### Using `dig` (Domain Information Groper)

**Install:** `dig` comes with `dnsutils` package. On macOS, it's pre-installed. On Linux: `sudo apt-get install dnsutils`

**Basic lookup — what's the IP?**
```bash
dig thewoolandwillow.com.au

; <<>> DiG 9.16.1-Ubuntu <<>> thewoolandwillow.com.au
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 2, ADDITIONAL: 3

;; QUESTION SECTION:
;thewoolandwillow.com.au.       IN      A

;; ANSWER SECTION:
thewoolandwillow.com.au.  3600   IN      CNAME   thewoolandwillow.azurestaticapps.net.
thewoolandwillow.azurestaticapps.net. 60 IN A     20.51.23.45

;; AUTHORITY SECTION:
azurestaticapps.net.    3600    IN      NS      ns1.azurestaticapps.net.
azurestaticapps.net.    3600    IN      NS      ns2.azurestaticapps.net.

;; Query time: 45 msec
;; SERVER: 8.8.8.8#53(8.8.8.8)
;; WHEN: Mon Mar 03 2026 14:30:45 UTC
;; MSG SIZE  rcvd: 156
```

**What to read:**
- `ANSWER SECTION` — Your actual records (CNAME pointing to Azure)
- `Query time: 45 msec` — How long the lookup took
- `status: NOERROR` — Everything worked (you'd see `NXDOMAIN` if domain doesn't exist)

**Lookup specific record type — what are the MX records?**
```bash
dig thewoolandwillow.com.au MX

;; ANSWER SECTION:
thewoolandwillow.com.au. 3600  IN      MX      10 mx.zoho.com.
thewoolandwillow.com.au. 3600  IN      MX      20 mx2.zoho.com.
thewoolandwillow.com.au. 3600  IN      MX      30 mx3.zoho.com.
```

**Lookup SPF/TXT records:**
```bash
dig thewoolandwillow.com.au TXT

;; ANSWER SECTION:
thewoolandwillow.com.au. 3600  IN      TXT     "v=spf1 include:zoho.com ~all"
thewoolandwillow.com.au. 3600  IN      TXT     "v=DKIM1; k=rsa; p=MIGfMA0BgkqhkiG9w0..."
```

**Query a specific nameserver directly (bypass your ISP's resolver):**
```bash
dig @ns1.registrar.com.au thewoolandwillow.com.au
```

This queries `ns1.registrar.com.au` directly instead of using your ISP's resolver. Useful for checking if the authoritative server has your latest changes.

**Trace the full lookup chain:**
```bash
dig +trace thewoolandwillow.com.au

; <<>> DiG 9.16.1-Ubuntu <<>> +trace thewoolandwillow.com.au

;; global options: +cmd
.                       518400  IN      NS      a.root-servers.net.
.                       518400  IN      NS      b.root-servers.net.
... (10 more root servers)

;; Received 262 bytes from 8.8.8.8#53(8.8.8.8) in 30 ms

au.                     172800  IN      NS      ns1.auix.net.
au.                     172800  IN      NS      ns2.auix.net.
... (more .au TLD servers)

;; Received 429 bytes from a.root-servers.net#53(a.root-servers.net) in 45 ms

thewoolandwillow.com.au. 3600  IN      NS      ns1.registrar.com.au.
thewoolandwillow.com.au. 3600  IN      NS      ns2.registrar.com.au.

;; Received 72 bytes from ns1.auix.net#53(ns1.auix.net) in 60 ms

thewoolandwillow.com.au. 3600  IN      CNAME   thewoolandwillow.azurestaticapps.net.
thewoolandwillow.azurestaticapps.net. 60 IN A   20.51.23.45

;; Received 110 bytes from ns1.registrar.com.au#53(ns1.registrar.com.au) in 35 ms
```

This shows the **entire chain**: root server → .au TLD server → your registrar's nameserver → your actual records. Invaluable for debugging.

### Using `nslookup` (Older, simpler)

`nslookup` is older and less powerful than `dig`, but sometimes more intuitive:

```bash
nslookup thewoolandwillow.com.au

Server:         8.8.8.8
Address:        8.8.8.8#53

Non-authoritative answer:
Name:   thewoolandwillow.com.au
Address: 20.51.23.45
```

**Interactive mode:**
```bash
nslookup
> server ns1.registrar.com.au        # Query a specific nameserver
> set type=MX                         # Look up MX records
> thewoolandwillow.com.au
```

### Using `host` (Simplest)

```bash
host thewoolandwillow.com.au

thewoolandwillow.com.au is an alias for thewoolandwillow.azurestaticapps.net.
thewoolandwillow.azurestaticapps.net has address 20.51.23.45

host -t MX thewoolandwillow.com.au

thewoolandwillow.com.au mail is handled by 10 mx.zoho.com.
thewoolandwillow.com.au mail is handled by 20 mx2.zoho.com.
thewoolandwillow.com.au mail is handled by 30 mx3.zoho.com.
```

---

## Part 6: Common DNS Problems and Fixes

### Problem 1: Website Doesn't Load ("Domain Not Found")

**Symptoms:** Browser says "thewoolandwillow.com.au cannot be reached" or "server not found"

**What's actually wrong:** DNS lookup is failing — the domain name isn't resolving to an IP

**Diagnosis steps:**

```bash
# Step 1: Is your domain registered?
dig thewoolandwillow.com.au

# If you see "status: NXDOMAIN" → domain doesn't exist or registrar hasn't activated it yet
# If you see an IP in the ANSWER section → domain exists and resolves
```

```bash
# Step 2: Are your nameservers configured?
dig thewoolandwillow.com.au NS

;; ANSWER SECTION:
thewoolandwillow.com.au. 86400  IN  NS  ns1.registrar.com.au.
thewoolandwillow.com.au. 86400  IN  NS  ns2.registrar.com.au.

# No NS records? → You haven't pointed your domain to a registrar yet
```

```bash
# Step 3: Is the CNAME record pointing to Azure?
dig thewoolandwillow.com.au CNAME

;; ANSWER SECTION:
thewoolandwillow.com.au. 3600  IN  CNAME  thewoolandwillow.azurestaticapps.net.

# No CNAME? → You haven't created the DNS record in your control panel
# Wrong value? → You pointed to the wrong Azure endpoint
```

**Fixes:**

| Diagnosis | Fix |
|-----------|-----|
| Domain not registered | Complete domain registration at your registrar |
| No nameservers | Point your domain to your registrar's nameservers (do this during registration) |
| No CNAME record | Add CNAME record in registrar's DNS control panel: `thewoolandwillow.com.au → thewoolandwillow.azurestaticapps.net` |
| CNAME points to wrong domain | Verify Azure's actual endpoint in Azure Portal, update CNAME |
| Cached old data | Wait for TTL to expire (or flush your browser cache: Ctrl+Shift+Delete) |

### Problem 2: Email Bounces Back ("User Unknown")

**Symptoms:** Email to info@thewoolandwillow.com.au gets rejected as "user unknown" or "mail server not found"

**What's actually wrong:** MX records aren't configured or point to wrong server

**Diagnosis:**

```bash
# Are your MX records configured?
dig thewoolandwillow.com.au MX

;; ANSWER SECTION:
thewoolandwillow.com.au. 3600  IN  MX  10 mx.zoho.com.
thewoolandwillow.com.au. 3600  IN  MX  20 mx2.zoho.com.
thewoolandwillow.com.au. 3600  IN  MX  30 mx3.zoho.com.

# If ANSWER is empty → no MX records exist
# If wrong servers listed → MX records point to wrong mail provider
```

```bash
# Can mail servers reach your mail server?
dig mx.zoho.com A

;; ANSWER SECTION:
mx.zoho.com.    300     IN      A       202.67.41.52

# If "NXDOMAIN" → the mail server domain doesn't exist (you have it wrong)
```

**Fixes:**

| Diagnosis | Fix |
|-----------|-----|
| No MX records | Add MX records in registrar's DNS: `mx.zoho.com (priority 10)`, `mx2.zoho.com (priority 20)`, `mx3.zoho.com (priority 30)` |
| Wrong mail server | Verify correct server names in Zoho Mail dashboard, update MX records |
| TTL still cached | Wait for TTL to expire, or ask sender to retry in 5-10 minutes |

### Problem 3: SPF/DKIM/DMARC Issues (Email goes to spam)

**Symptoms:** Emails you send from Zoho go straight to recipient's spam folder

**What's actually wrong:** SPF or DKIM records are missing or misconfigured

**Diagnosis:**

```bash
# Check SPF record
dig thewoolandwillow.com.au TXT | grep spf

thewoolandwillow.com.au. 3600  IN  TXT "v=spf1 include:zoho.com ~all"

# If no output → SPF record is missing
# If output shows different domain → SPF points to wrong server
```

```bash
# Check DKIM record
dig default._domainkey.thewoolandwillow.com.au TXT

;; ANSWER SECTION:
default._domainkey.thewoolandwillow.com.au. 3600 IN TXT "v=DKIM1; k=rsa; p=MIGfMA0..."

# If "NXDOMAIN" → DKIM record doesn't exist (you're missing this)
# If no "p=..." → DKIM record is incomplete
```

**Fixes:**

| Diagnosis | Fix |
|-----------|-----|
| No SPF record | Add TXT record: `v=spf1 include:zoho.com ~all` |
| SPF includes wrong domain | Change `include:` to the correct mail provider |
| No DKIM record | Get DKIM public key from Zoho Mail dashboard, add as TXT record under `default._domainkey.thewoolandwillow.com.au` |
| DKIM key incomplete | Zoho's DKIM record is very long; make sure you copied the entire value |

**Testing email authentication:**

Use MXToolbox.com:
1. Go to https://mxtoolbox.com/spf.aspx
2. Enter `thewoolandwillow.com.au`
3. It will check your SPF, DKIM, and DMARC records and highlight any issues

### Problem 4: Azure Deployment Works, But Domain Still Shows Old Website

**Symptoms:** You deployed your React SPA to Azure, but visiting thewoolandwillow.com.au still shows old content

**What's actually wrong:** CNAME record wasn't updated, or DNS is cached

**Diagnosis:**

```bash
# What's your CNAME pointing to?
dig thewoolandwillow.com.au CNAME

;; ANSWER SECTION:
thewoolandwillow.com.au. 3600  IN  CNAME  old-hosting.example.com.

# If points to old hosting → you haven't updated the CNAME
# If correct but old site still loads → browser cache or Azure propagation delay
```

```bash
# What IP does your CNAME resolve to?
nslookup thewoolandwillow.azurestaticapps.net
```

Compare this to what Azure says your endpoint IP should be. Mismatch? Azure DNS is still propagating (wait 15-20 minutes).

**Fixes:**

| Diagnosis | Fix |
|-----------|-----|
| CNAME points to old host | Update CNAME in DNS control panel to Azure endpoint |
| CNAME is correct but old site loads | 1) Flush browser cache (Ctrl+Shift+Delete), 2) Try from different network, 3) Wait 15-20 min for DNS propagation |
| Different results from `dig` vs browser | You're seeing cached results. Use `dig +nocache` or wait for TTL to expire |

### Problem 5: Can't Find Your Domain's Nameserver

**Symptoms:** You're trying to query your authoritative nameserver but `dig` says "connection refused" or times out

**What's actually wrong:** Nameserver address is wrong or nameserver is down

**Diagnosis:**

```bash
# What nameservers are configured for your domain?
dig thewoolandwillow.com.au NS

;; ANSWER SECTION:
thewoolandwillow.com.au. 86400  IN  NS  ns1.registrar.com.au.
thewoolandwillow.com.au. 86400  IN  NS  ns2.registrar.com.au.

# Now query one directly
dig @ns1.registrar.com.au thewoolandwillow.com.au

# If timeout or "connection refused" → nameserver is down or address is wrong
```

**Fixes:**

| Diagnosis | Fix |
|-----------|-----|
| Nameserver IP is wrong | Check your registrar's documentation for correct NS addresses |
| Nameserver is down | Check your registrar's status page; contact support if down |
| You changed registrars | Update NS records at old registrar to point to new registrar's nameservers |

---

## Part 7: The Propagation Myth Explained

One more time, because it's important:

**❌ Wrong mental model:** "DNS changes propagate globally like a wave, taking 24-48 hours to reach everyone"

**✅ Right mental model:** "Cached DNS answers expire at different times on different resolvers worldwide. New queries after the TTL expires get fresh answers."

### What Happens When You Change a DNS Record

```
You make change:  Registrar's nameserver is updated immediately
                  ↓

Recursive resolver  Has cached answer → gives you old answer
that has it cached  (until TTL expires)

                  When TTL expires → re-queries authoritative server
                                    → gets new answer
                                    → caches new answer


Recursive resolver  Doesn't have it   → queries authoritative server
that doesn't        cached            → gets new answer immediately
have it cached                        → caches it
```

### Why Different People See Different Things

Your friend in Melbourne made a DNS query 5 minutes ago. Their ISP resolver cached your old IP for 1 hour. You change the DNS record. They still get the old IP for the next 55 minutes because **their resolver has a cached copy**.

You yourself query from a different ISP. That resolver doesn't have a cached copy, so it queries the authoritative server immediately and gets the new answer.

This is **not propagation**. It's **cache expiry**.

### How to Minimize "Propagation" Time

1. **Before your change:** Lower TTL to 300 seconds (5 minutes)
   - This ensures the maximum "propagation" window is 5 minutes
   - Costs you: 12x more DNS queries for 1 week

2. **Make your change:** Update DNS records
   - Takes effect on authoritative nameserver immediately

3. **Wait:** Let time pass
   - Most resolvers will refresh within 5-10 minutes
   - If someone queries within the old TTL, they get old answer
   - Once the TTL expires, they get new answer

4. **After change is stable:** Raise TTL back to 3600+ seconds
   - Reduces query load

### For Your Azure/Zoho Setup

If you're switching from one provider to another:

**Week before:** Lower TTL on all records to 300 seconds
**Day of switch:**
- Update MX records (Zoho will take effect in seconds)
- Update CNAME record (Azure will take effect in seconds)
- Old mail might bounce for a few minutes while caches expire
- People visiting your site might see old Azure endpoint for a few minutes

**After 24 hours:** Raise TTL back to 3600

---

## Part 8: Final Checklist for Launch

Before you launch thewoolandwillow.com.au, verify:

```
DOMAIN REGISTRATION
☐ Domain registered at registrar
☐ Registrar's nameservers are set as primary nameservers
☐ Registrar control panel is accessible

AZURE STATIC WEB APPS
☐ React SPA deployed to Azure
☐ Azure provided your custom domain endpoint
  (Usually: thewoolandwillow.azurestaticapps.net or similar)
☐ Azure provided you with validation records (might be TXT)
☐ CNAME record created: thewoolandwillow.com.au → [Azure endpoint]
☐ WWW record created: www.thewoolandwillow.com.au → [Azure endpoint]
☐ SSL certificate issued by Azure
☐ Test: visit https://thewoolandwillow.com.au and website loads

ZOHO MAIL SETUP
☐ Zoho account created for your domain
☐ Zoho gave you MX records (should be mx.zoho.com, mx2.zoho.com, mx3.zoho.com)
☐ MX records created at registrar (with correct priorities: 10, 20, 30)
☐ SPF record created: v=spf1 include:zoho.com ~all
☐ DKIM public key copied from Zoho
☐ DKIM record created: default._domainkey.thewoolandwillow.com.au → [Zoho's key]
☐ DMARC record created (optional but recommended)
☐ Test: send email to info@thewoolandwillow.com.au and confirm it arrives

DNS VERIFICATION
☐ Run: dig thewoolandwillow.com.au
  (Should show CNAME pointing to Azure endpoint)
☐ Run: dig thewoolandwillow.com.au MX
  (Should show 3 MX records from Zoho)
☐ Run: dig default._domainkey.thewoolandwillow.com.au TXT
  (Should show DKIM public key)
☐ Run: dig +trace thewoolandwillow.com.au
  (Should complete full chain from root to your IP)

LIVE TESTING
☐ Clear browser cache
☐ Visit https://thewoolandwillow.com.au from multiple devices
☐ Website loads with SSL (green lock)
☐ Send test email to info@thewoolandwillow.com.au from external email
☐ Email arrives in Zoho mailbox
☐ Check MXToolbox for email authentication health
```

---

## Summary: DNS for The Wool and Willow

**What DNS does:** It's the address book that translates `thewoolandwillow.com.au` into an IP address that browsers can reach.

**For your website:** CNAME records point your domain to Azure Static Web Apps, which hosts your React SPA.

**For your email:** MX records point to Zoho Mail servers, which host your customer email. SPF and DKIM records prevent spoofing and spam filtering.

**When something breaks:** Use `dig` to trace the lookup chain and find which record is misconfigured.

**The key insight:** DNS isn't magic. It's just a database of simple key-value pairs (domain name → IP address, domain name → mail server, etc.) that the internet queries billions of times per day. Understanding how those queries work — the recursive resolver → root server → TLD server → authoritative nameserver chain — gives you the power to debug anything that goes wrong.

When your wedding venue website goes live, DNS is working perfectly if no one thinks about it. It's broken if anyone can't reach you. Now you have the knowledge to keep it working and fix it when it's not.
