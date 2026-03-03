# How the Web Serves a Page

## Why This Matters for The Wool and Willow

When a couple searches "wedding venues in [location]" and lands on thewoolandwillow.com.au, they don't think about servers, certificates, or CDNs. They just expect the site to load instantly, look beautiful, and let them book a tour. But behind that seamless experience is a sophisticated dance of systems—DNS servers, global edge networks, security protocols, and browser engines—all working together in milliseconds.

Understanding *how* your site reaches users matters because:

1. **Performance affects bookings**: A 1-second delay in page load can reduce conversions by 7%. If a couple is browsing on mobile while on the go, every millisecond counts.
2. **Your Azure setup is optimized but not automatic**: You're using Azure Static Web Apps with a React SPA—a modern, efficient stack. But knowing how it works helps you troubleshoot issues and make better decisions about caching, asset optimization, and redirects.
3. **Security reassures customers**: When visitors see the green lock icon in their browser, they trust you with their details. Knowing how SSL/TLS works means you understand why that trust is real and not false comfort.
4. **Troubleshooting requires mental models**: When something goes wrong—a page won't load, CSS isn't applying, a redirect loops—you'll debug faster if you understand the journey data takes from server to screen.

This document walks you through the complete lifecycle of serving a web page, from the moment someone types your URL to when they see your React interface on their screen.

---

## Part 1: The HTTP Request/Response Lifecycle

### The Big Picture: A Full Journey

When you visit `thewoolandwillow.com.au`, your browser doesn't magically display content. Instead, it orchestrates a carefully choreographed series of steps, each of which must succeed for the page to render. Let's trace the journey step by step.

```mermaid
sequenceDiagram
    actor User as User (Browser)
    participant Resolver as DNS Resolver
    participant Authoritative as Authoritative DNS
    participant TLS as TLS Server
    participant LoadBalancer as Azure Load Balancer
    participant CDN as Azure CDN Edge
    participant Origin as Azure Static Web Apps<br/>(Origin Server)
    participant BrowserEngine as Browser Engine<br/>(Rendering)

    User->>Resolver: 1. DNS Query: "What's the IP for thewoolandwillow.com.au?"
    Resolver->>Authoritative: Recurse: Forward query
    Authoritative-->>Resolver: "134.209.18.45 (Azure CDN)"
    Resolver-->>User: IP Address Resolved

    User->>CDN: 2. TCP Handshake (SYN)
    CDN-->>User: SYN-ACK
    User->>CDN: ACK
    Note over User,CDN: TCP Connection Established

    User->>CDN: 3. TLS Handshake<br/>(ClientHello, ServerHello, Cert Exchange)
    CDN-->>User: Server Certificate (Let's Encrypt)
    User->>CDN: Client Key Exchange, Finished
    CDN-->>User: Server Finished
    Note over User,CDN: Encrypted HTTPS Channel Ready

    User->>CDN: 4. HTTP GET Request<br/>GET / HTTP/1.1<br/>Host: thewoolandwillow.com.au
    alt CDN Has Cached Version
        CDN-->>User: 200 OK (from edge cache)<br/>HTML, CSS, JS, Assets
    else Cache Miss
        CDN->>Origin: Forward request to origin
        Origin->>Origin: Process request (React build)
        Origin-->>CDN: 200 OK + Headers (Cache-Control, ETag)
        CDN-->>User: 200 OK (from origin, now cached)
    end

    User->>BrowserEngine: 5. Browser Parses Response
    BrowserEngine->>BrowserEngine: Build DOM Tree<br/>Load CSS → CSSOM<br/>Load JS Files (React)
    BrowserEngine->>BrowserEngine: Create Render Tree<br/>Paint Layer<br/>Composite Layers
    BrowserEngine-->>User: Rendered Page Visible

    User->>User: 6. React Initializes<br/>(Hydration on SPA)
    User->>User: Event Listeners Attached<br/>Client-Side Routing Ready
```

### Step 1: DNS Resolution – Finding Your Server

**What's happening**: Your browser needs to know where `thewoolandwillow.com.au` actually lives. It sends a DNS query to a recursive resolver (usually provided by your ISP or a service like Cloudflare).

```
User Types: thewoolandwillow.com.au
                    ↓
Browser asks ISP's DNS Resolver: "Where is this domain?"
                    ↓
Resolver queries authoritative nameservers
                    ↓
Authoritative responds: "That domain points to IP 1.2.3.4"
                    ↓
Browser learns the destination IP
```

**For The Wool and Willow specifically**: Your domain's nameservers point to Azure's CDN infrastructure. Azure automatically manages these DNS records for you. When someone visits thewoolandwillow.com.au, they're actually routed to the nearest CDN edge node geographically—if they're in Melbourne, they hit the Melbourne edge; if they're in Sydney, the Sydney edge. This happens at the DNS level through Anycast routing.

**Key takeaway**: DNS is the phonebook of the internet. It's fast (usually cached), but it's one of the first places a slow connection can hurt. You don't control this directly, but Azure's setup is optimized.

---

### Step 2: TCP Connection – Opening a Conversation

**What's happening**: Once your browser has the IP address, it opens a TCP connection (the underlying protocol that HTTPS uses). This is the famous "three-way handshake":

```
Browser → Server: SYN (Can we talk?)
                    ↓
Server → Browser: SYN-ACK (Yes, and here's my sequence number)
                    ↓
Browser → Server: ACK (Got it, connection open)
                    ↓
TCP Connection Established
```

**Why this matters**: TCP ensures that data arrives in order and nothing gets lost. Every request to your server starts with this handshake, so it's a real cost in terms of latency. On slow networks (mobile, rural), this can add 50-200ms.

**For your site**: Azure's CDN edge nodes are distributed globally. When a visitor connects, they're likely connecting to an edge node geographically close to them, not the origin server in a distant data center. This reduces latency dramatically.

---

### Step 3: TLS Handshake – Establishing Encryption

**What's happening**: HTTPS (HTTP Secure) wraps HTTP in an encryption layer called TLS (Transport Layer Security). Before any data is sent, the browser and server must negotiate an encrypted channel.

```
Browser: "Hi, I want a secure connection. Here are my cipher suites."
                    ↓
Server: "Great! I'm using TLS 1.3. Here's my certificate."
                    ↓
Browser: "Is this certificate real? Let me check the certificate chain..."
                    ↓
Browser: (Verifies certificate is signed by a trusted CA like Let's Encrypt)
                    ↓
Browser & Server: "We've agreed on encryption keys. Let's talk."
                    ↓
TLS Handshake Complete. All data is now encrypted.
```

**Certificate chain explained**: Your certificate isn't just magically trusted. It's signed by an intermediate CA (certificate authority), which is signed by a root CA. The browser has a list of trusted root CAs built in. When it sees your certificate, it verifies the entire chain back to a root it trusts.

```
Your Certificate (thewoolandwillow.com.au)
    ↑ signed by
Intermediate CA (Let's Encrypt Authority X3)
    ↑ signed by
Root CA (ISRG Root X1)
    ↑ trusted by
Browser's Root CA Store
```

**For The Wool and Willow**: Azure Static Web Apps provides free SSL certificates through Let's Encrypt. This is entirely automatic—you don't need to buy certificates or renew them. Every visitor gets a secure, encrypted connection at no extra cost.

**Security detail**: TLS 1.3 (the modern standard) is faster than older versions because it reduces handshake steps. Your site likely uses TLS 1.3, which means this step is typically 1-2 network round trips, adding ~25-100ms depending on network latency.

---

### Step 4: HTTP Request – Asking for Content

**What's happening**: Once the encrypted tunnel is open, the browser sends an HTTP request:

```http
GET / HTTP/1.1
Host: thewoolandwillow.com.au
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Cache-Control: max-age=0
Connection: keep-alive
```

**What each header means**:
- `GET /` — HTTP method (retrieve the root path) and path
- `Host` — Which domain we're requesting (important if the server hosts multiple domains)
- `User-Agent` — What browser is making the request (servers use this for compatibility)
- `Accept-Encoding` — Which compression formats the browser can decompress (gzip, brotli)
- `Cache-Control` — Instructions about caching (here, bypass cache and get fresh content)

**HTTP Methods at a glance**:

| Method | Purpose | Safe? | Idempotent? |
|--------|---------|-------|-------------|
| GET | Retrieve data | Yes | Yes |
| POST | Create new data | No | No |
| PUT | Replace entire resource | No | Yes |
| DELETE | Remove resource | No | Yes |
| PATCH | Partial update | No | No |
| HEAD | Like GET but no response body | Yes | Yes |

For your wedding site, visitors use GET requests to view pages, POST requests if they submit a contact form or booking request.

---

### Step 5: Server Response – What Comes Back

**What's happening**: The server (Azure Static Web Apps) processes the request and sends back a response:

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 45230
Cache-Control: public, max-age=3600, must-revalidate
ETag: "abc123def456"
Date: Mon, 03 Mar 2026 10:30:00 GMT
Server: Microsoft-IIS/10.0
Set-Cookie: session=xyz789; Path=/; HttpOnly; Secure

<!DOCTYPE html>
<html>
<head>
    <title>The Wool and Willow - Premium Wedding Venue</title>
    <link rel="stylesheet" href="/css/main.css">
</head>
<body>
    <div id="root"></div>
    <script src="/js/react-app.js"></script>
</body>
</html>
```

**Response headers explained**:
- `200 OK` — Status code: request succeeded
- `Content-Type` — Data format (here, HTML)
- `Cache-Control` — How long can this be cached? (3600 seconds = 1 hour)
- `ETag` — A fingerprint of this resource; if it changes, ETag changes
- `Set-Cookie` — Browsers store this and send it with future requests

### HTTP Status Codes in Practice

For The Wool and Willow, here are the most important status codes:

| Code | Meaning | Example in Your Site |
|------|---------|----------------------|
| **200** | OK, request succeeded | Page loaded successfully |
| **301** | Moved permanently | Redirect from old URL to new one (SEO-friendly) |
| **304** | Not Modified | Browser has current version; don't re-download |
| **400** | Bad Request | Form submission with invalid data |
| **404** | Not Found | User typed wrong URL, or asset (image, CSS) missing |
| **500** | Server Error | Backend crashed or error in code |
| **503** | Service Unavailable | Server is down or temporarily overloaded |

**Common scenario**: A user visits your old URL `/contact-us` but you've moved it to `/book-a-tour`. Your server responds with `301 Moved Permanently: Location: /book-a-tour`. The browser automatically follows this redirect and fetches the new page. To the user, it's seamless.

---

### Step 6: Browser Rendering – DOM to Pixels

**What's happening**: The browser receives HTML, CSS, and JavaScript, then transforms it into a visible page.

```mermaid
flowchart TD
    A["1. Parse HTML<br/>(Build DOM Tree)"] --> B["2. Load CSS Files<br/>(Build CSSOM)"]
    B --> C["3. Merge DOM + CSSOM<br/>(Create Render Tree)"]
    C --> D["4. Layout<br/>(Calculate positions & sizes)"]
    D --> E["5. Paint<br/>(Draw pixels)"]
    E --> F["6. Composite<br/>(Blend layers)"]
    F --> G["Page Visible"]

    H["Load JavaScript"] --> I["Execute Scripts<br/>(React initializes)"]
    I --> J["Event Listeners<br/>Client-Side Routing"]
    J --> G

    style A fill:#e1f5ff
    style B fill:#e1f5ff
    style C fill:#fff3e0
    style D fill:#fff3e0
    style E fill:#fff3e0
    style F fill:#fff3e0
    style G fill:#c8e6c9
    style H fill:#f3e5f5
    style I fill:#f3e5f5
    style J fill:#f3e5f5
```

**Detailed breakdown**:

1. **Parse HTML** — Browser reads the HTML and builds the DOM (Document Object Model), a tree structure representing all elements.

2. **Load CSS** — Browser fetches CSS files and builds the CSSOM (CSS Object Model), which describes how each element should be styled.

3. **Render Tree** — Browser merges DOM and CSSOM to create a render tree containing only visible elements (hidden elements excluded).

4. **Layout** — Browser calculates exact positions and sizes of all elements. This is expensive—if you have many nested elements, layout can become a bottleneck.

5. **Paint** — Browser rasterizes (converts) elements into pixels on the screen. Each element might be painted to a separate layer for performance.

6. **Composite** — Browser blends layers together to produce the final image. Modern browsers use GPU acceleration here for speed.

7. **JavaScript Execution** — While the above happens, the browser also loads and executes JavaScript. For your React SPA, this is critical—React needs to initialize and take over the page.

**For The Wool and Willow's React app**: Once the initial HTML loads (which is mostly just `<div id="root"></div>`), React runs and renders your entire UI on the client. This is why your bundle size matters—larger JavaScript files take longer to download and parse.

---

## Part 2: Understanding Your Infrastructure

### Static vs. Dynamic Hosting

**Traditional Dynamic Hosting** (like a PHP or Node.js server):
- Every request triggers code execution on the server
- Server queries databases, runs business logic, generates HTML
- Can be slow if many users request simultaneously
- Needs active server management (restart if it crashes)

```
Request → Server (executes code) → Database query → Generates HTML → Response
```

**Static Web Hosting** (like Azure Static Web Apps):
- Content is pre-built and stored as files
- Server (or CDN edge) just returns files, no code execution
- Lightning fast because it's just file serving
- Scales infinitely—no code to crash

```
Request → CDN Edge (file lookup) → Return pre-built HTML/CSS/JS → Response
```

**For The Wool and Willow**: You're using static hosting because your React SPA is built once during deployment, then deployed as static files. When a user visits, they get:
- Pre-built HTML shell (`index.html`)
- Bundled JavaScript (`react-app.js`)
- CSS files
- Images and assets

All of this is just files sitting on disk. There's no Node.js server running, no database queries happening at request time. This is fast, cheap, and reliable.

**When would you need dynamic hosting?** If you wanted real-time features like:
- Live tour bookings showing availability from a database
- Personalized recommendations
- Admin dashboard for managing bookings

Right now, you probably don't need these. But if you did, you'd need an API backend (separate service) that your React frontend calls.

---

### How Azure Static Web Apps Works

```
┌─────────────────────────────────────────────────────────┐
│                    Your Local Machine                   │
│         (You write React, CSS, JavaScript)              │
└──────────────────┬──────────────────────────────────────┘
                   │
                   │ git push
                   │
┌──────────────────▼──────────────────────────────────────┐
│              GitHub / Azure Repo                         │
│           (You store source code here)                  │
└──────────────────┬──────────────────────────────────────┘
                   │
                   │ Webhook trigger
                   │
┌──────────────────▼──────────────────────────────────────┐
│           Azure Static Web Apps Build Service           │
│  1. npm install                                          │
│  2. npm run build (creates /dist or /build folder)     │
│  3. Deploy contents to edge nodes globally              │
└──────────────────┬──────────────────────────────────────┘
                   │
        ┌──────────┼──────────┬──────────┐
        │          │          │          │
   ┌────▼──┐ ┌────▼──┐ ┌────▼──┐ ┌────▼──┐
   │ Sydney│ │Melbourne
   │ Edge  │ │ Edge  │ │London │ │Tokyo  │
   │ Node  │ │ Node  │ │ Node  │ │ Node  │
   └────┬──┘ └────┬──┘ └────┬──┘ └────┬──┘
        │         │         │         │
        └─────────┼─────────┼─────────┘
                  │
           Visitor's Browser
          (Gets HTML/CSS/JS)
```

**How the deployment works**:

1. You write code locally and push to GitHub
2. Azure detects the push (via webhook)
3. Azure runs your build command (`npm run build` for React)
4. The built files are copied to Azure's global CDN
5. Visitors anywhere in the world get your site served from a nearby edge node

**The build step is critical**: Azure runs `npm run build`, which:
- Bundles all your React components into optimized JavaScript
- Minifies CSS and JavaScript (removes unnecessary whitespace)
- Generates optimized HTML
- Copies static assets

This happens once, not on every request. So deployment is a one-time cost.

---

### CDN and Edge Caching

A CDN (Content Delivery Network) is a distributed system of servers (edge nodes) spread across the globe. When Azure Static Web Apps says it "serves globally," it's using a CDN.

```
Without CDN (Origin-only):
Visitor in Tokyo → Long distance → Origin in US → 200ms latency

With CDN:
Visitor in Tokyo → Nearby Tokyo Edge Node → <20ms latency
                   (If cache miss, Tokyo edge fetches from origin, caches it, serves)
```

**How caching works on edges**:

1. **First visitor from Tokyo** requests your homepage
2. Tokyo edge doesn't have it, so it fetches from the origin (US)
3. Origin sends back: `Cache-Control: public, max-age=3600`
4. Tokyo edge caches the file for 1 hour
5. **Next visitor from Tokyo** gets the file from the local edge—instant

**Cache-Control headers**:

```
Cache-Control: public, max-age=3600
```

- `public` — Can be cached by CDN edges and browsers
- `max-age=3600` — Cache for 3600 seconds (1 hour)

```
Cache-Control: public, max-age=31536000, immutable
```

- `immutable` — This file will never change (use for versioned assets like `app-abc123def.js`)
- `max-age=31536000` — Cache for 1 year

**For your site**:
- HTML (`index.html`) — `max-age=3600` (1 hour). You want updates to appear relatively quickly
- CSS/JS bundles — `max-age=31536000` (1 year). These are versioned by build, so they never change
- Images — `max-age=86400` (1 day)

**ETags** (Entity Tags):

When the edge's cache expires, it doesn't always re-download. Instead:

```
Browser: "I have version abc123. Do you have anything newer?"
           (If-None-Match: abc123)
                    ↓
Server: "Nope, you have the latest."
           (304 Not Modified)
                    ↓
Browser: Uses cached version
```

This saves bandwidth. The file wasn't re-downloaded; the browser just confirmed it still has the latest.

---

## Part 3: Security – SSL/TLS in Depth

### Why HTTPS Matters

When a visitor enters their email or phone number on your site, the data travels from their browser to your server. Without encryption, it's sent as plain text—anyone on the network (ISP, WiFi router) could intercept it.

HTTPS encrypts this data, so only your server can read it.

```
Without HTTPS:
Visitor → [Email: test@example.com] → ISP can see → Server

With HTTPS:
Visitor → [Encrypted blob: 8f3k#$d9] → ISP can't see → Server (decrypts)
```

---

### The TLS Handshake in Detail

Here's the full conversation between browser and server:

```
1. Browser sends ClientHello:
   - TLS versions it supports (1.2, 1.3)
   - Cipher suites it can use
   - Supported compression algorithms

2. Server sends ServerHello:
   - Chosen TLS version (1.3)
   - Chosen cipher suite

3. Server sends Certificate:
   - Server's public key
   - Certificate chain proving identity
   - Signature from a trusted CA

4. Browser verifies certificate:
   - Is it signed by a trusted CA?
   - Is the domain name correct?
   - Is it expired?

5. Both exchange session keys:
   - Browser and server agree on encryption keys
   - All further communication uses these keys

6. Both send Finished:
   - Confirmation that handshake succeeded
   - All data from here is encrypted
```

**For The Wool and Willow**: Let's Encrypt (the free CA) issues certificates that are valid for 90 days. Azure automatically renews them before expiry, so you never have to think about it.

---

### Certificate Chain of Trust

Your certificate isn't just trusted magically. It's part of a chain:

```
Your Certificate
  ↑ signed by
Let's Encrypt Intermediate CA X3
  ↑ signed by
ISRG Root CA X1
  ↑ trusted by (preloaded in)
Browser's Root Store
```

The browser already has ISRG Root X1 in its trusted list. When it sees your certificate signed by an intermediate signed by the root, it trusts you.

---

### HSTS – Forcing HTTPS Everywhere

Your server can respond with:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

This tells the browser:
- **For the next year**, always use HTTPS for this domain
- **Even if** you type `http://thewoolandwillow.com.au`, the browser silently converts to HTTPS
- **Include subdomains**, so `blog.thewoolandwillow.com.au` also gets HTTPS

This prevents "downgrade attacks" where an attacker tricks you into using HTTP.

---

## Part 4: Performance Fundamentals

### Core Web Vitals – What Google Cares About

Google measures three key metrics for user experience:

**1. LCP (Largest Contentful Paint)** — When is the biggest element visible?

```
0ms: User clicks link
300ms: [waiting for server...]
800ms: [Largest element (hero image) visible] ← LCP
       This should be < 2.5 seconds
1200ms: [page fully loaded]
```

For your venue site, the hero image on the homepage is likely the LCP element. If it's a 5MB photograph, it'll hurt LCP.

**2. FID (First Input Delay)** – When can the user interact?

```
User clicks "Book a Tour" button
↓
Browser is busy parsing JavaScript
↓
100ms later [finally responds to click] ← FID
             (This should be < 100ms)
```

If your React bundle is 500KB and takes 200ms to parse, FID suffers.

**3. CLS (Cumulative Layout Shift)** — Does the page jump around?

```
[Heading]
[Some text]
           ← Image loading here...
[Some text]
[Image finally loads, pushes text down!] ← Layout shift
```

Avoid specifying missing image dimensions. Always include width/height so browsers reserve space.

```html
<!-- Bad: Image loads, layout shifts -->
<img src="hero.jpg" alt="Venue">

<!-- Good: Dimension reserved, no shift -->
<img src="hero.jpg" alt="Venue" width="800" height="600">
```

---

### What Affects Load Time

```
Total Load Time = DNS + TCP + TLS + Download + Parse + Render
```

For your site:

| Factor | Typical Time | How to Improve |
|--------|--------------|----------------|
| **DNS** | 20-100ms | Usually fine; Azure handles it |
| **TCP + TLS** | 50-150ms | Azure's CDN edge reduces latency |
| **Download HTML** | 10-50ms | Already small; optimize images instead |
| **Download Assets** | 100-500ms | Biggest bottleneck; minify, compress, defer non-critical |
| **Parse JavaScript** | 50-300ms | Reduce bundle size; use code-splitting |
| **Render** | 50-200ms | Optimize React components; avoid expensive layouts |

**The 80/20 rule**: 80% of your load time is probably from JavaScript parsing and CSS rendering, not the network. Optimizing your React bundle (tree-shake unused code, split routes) pays more dividends than anything else.

---

### Bundle Size Matters

Your React app is bundled into JavaScript:

```
Your React components (small)
+ React library (35KB gzip)
+ Third-party libraries
= Total bundle (? KB)
```

When a visitor loads your site, their browser must:
1. Download the entire bundle
2. Decompress it (gzip/brotli)
3. Parse all JavaScript (CPU intensive)
4. Execute React initialization

Larger bundle = slower everything.

**For your site**: Use tools like Webpack Bundle Analyzer to see what's taking up space. Remove unused dependencies. Lazy-load routes (only load the booking page code when someone visits `/book`).

---

### How Images Affect Performance

Images are often the largest assets. A single 4MB photo takes ~30 seconds on a 1Mbps mobile connection.

```html
<!-- Bad: Single large image -->
<img src="venue-photo.jpg" alt="Venue" width="1200" height="800">
<!-- File: 4.5MB -->

<!-- Better: Responsive images -->
<img src="venue-photo-small.jpg" alt="Venue" width="1200" height="800">
<!-- Desktop: 1.2MB, Mobile: 200KB -->

<!-- Even better: Modern formats + sizes -->
<picture>
  <source srcset="venue.webp" type="image/webp">
  <source srcset="venue.jpg" type="image/jpeg">
  <img src="venue.jpg" alt="Venue" width="1200" height="800">
</picture>
<!-- WebP: 600KB (smaller), JPEG fallback: 900KB -->
```

Use next-generation formats (WebP, AVIF) with fallbacks. Serve smaller images to mobile. Use responsive images.

---

## Part 5: Practical Troubleshooting

### "The site won't load"

**Diagnosis steps**:

1. **Check the browser console** (F12 → Console tab)
   - Are there JavaScript errors?
   - Look for red error messages

2. **Check Network tab** (F12 → Network)
   - Did the initial HTML request succeed (200)?
   - Are CSS/JS files loading (200) or failing (404)?
   - Is there a timeout (took > 30 seconds)?

3. **Check what's actually being requested**
   ```
   If you see 404 for /js/bundle.js, the file isn't where expected.
   Check Azure Static Web Apps configuration.
   ```

4. **Try a different network**
   - If only WiFi fails, it's a network/firewall issue, not your site
   - If mobile data also fails, it's likely your site's problem

---

### "The site loads slowly"

**Check load time breakdown** (Network tab):

```
HTML request: 50ms (total time)
  - Download: 30ms (network latency)
  - Server processing: 20ms

JS bundle: 300ms (total time)
  - Download: 200ms (network latency)
  - Parse/Execute: 100ms (browser CPU)
```

**If download is slow**: Check file sizes. Use compression (gzip, brotli). Check Azure CDN region.

**If parsing is slow**: Bundle size is too large. Split code. Remove unused dependencies.

---

### "Pages won't redirect"

**Common causes**:

1. **Typo in redirect rule** — Check your `staticwebapp.config.json`
   ```json
   {
     "routes": [
       {
         "route": "/old-path",
         "redirect": "/new-path",
         "statusCode": 301
       }
     ]
   }
   ```

2. **Infinite redirect loop**
   - Route A redirects to B
   - Route B redirects back to A
   - Browser keeps following them forever
   - Check your redirect chain

3. **SPA routing conflict**
   - Your React app has routes (handled client-side)
   - Azure Static Web Apps has routes (handled server-side)
   - They can conflict
   - Solution: Use `"fallback": "index.html"` for SPA routing

---

### "CSS/Images aren't loading"

**Likely cause**: 404 errors for assets. Check:

1. **File exists in deployment**
   ```
   Your build output:
   /dist/index.html
   /dist/css/main.css ← Must exist
   /dist/images/hero.jpg ← Must exist
   ```

2. **Path is correct**
   ```html
   <!-- Bad: Absolute path might fail -->
   <img src="/images/hero.jpg">

   <!-- Better: Relative to current location -->
   <img src="./images/hero.jpg">
   ```

3. **File was deployed**
   - Check Azure portal to confirm deployment succeeded
   - Check build logs for errors during `npm run build`

---

### "HTTPS certificate error"

**You see**: "Your connection is not private" / "Invalid certificate"

**Causes**:

1. **Certificate expired** — Let's Encrypt certs last 90 days. If Azure isn't auto-renewing, you're in trouble. Check Azure portal.

2. **Domain mismatch** — Certificate is for `thewoolandwillow.com.au` but you're visiting `www.thewoolandwillow.com.au`. The certificate must match exactly.

3. **Certificate chain broken** — Browser can't verify the certificate. Usually a temporary issue; retry.

4. **Computer clock is wrong** — If your system time is way off, certificates might look expired. Check device time.

---

### "Mobile is slow but desktop is fast"

**Causes**:

1. **Mobile network latency** — Even with 4G, latency is higher. Can't fix from your end.

2. **JavaScript parsing** — Mobile CPUs are slower. Large bundles parse slower. Solution: Reduce bundle size, use code-splitting.

3. **Image sizes** — You're serving full-resolution images to mobile. Serve responsive/smaller images instead.

4. **Render performance** — React component re-renders are expensive on slower mobile hardware. Profile and optimize.

---

## Part 6: Your Site's Journey – From DNS to React

Let's trace a complete example for The Wool and Willow:

**Scenario**: Someone in Melbourne visits `thewoolandwillow.com.au` on their phone.

```
1. [0ms] User types URL and hits Enter

2. [5ms] Browser asks ISP DNS: "What's the IP for thewoolandwillow.com.au?"

3. [20ms] DNS replies: "1.2.3.4" (Azure CDN anycast address)

4. [30ms] Browser opens TCP connection to 1.2.3.4
         (Three-way handshake: SYN, SYN-ACK, ACK)

5. [60ms] Browser initiates TLS handshake
         - Sends supported cipher suites
         - Server responds with Let's Encrypt certificate
         - Both agree on encryption keys

6. [150ms] Browser sends HTTP GET request for /
          GET / HTTP/1.1
          Host: thewoolandwillow.com.au

7. [160ms] Melbourne CDN edge checks cache
          "Do I have index.html?"

          Option A: Cache hit (normal case)
            → Returns immediately from edge

          Option B: Cache miss (first request, or cache expired)
            → Requests from origin (Azure origin in US)
            → Takes additional 100-200ms
            → Caches response locally

8. [200ms] Browser receives HTML response
          <html>
            <head>
              <link rel="stylesheet" href="/css/main.css">
              <link rel="stylesheet" href="/css/booking.css">
            </head>
            <body>
              <div id="root"></div>
              <script src="/js/app-bundle.js"></script>
            </body>
          </html>

9. [210ms] Browser starts parsing HTML
          Discovers CSS dependencies

10. [230ms] Browser fetches CSS files
           /css/main.css [100KB gzip]
           /css/booking.css [30KB gzip]

           Melbourne edge serves from cache (cached during previous deployment)
           Download: ~100ms on 4G

11. [350ms] CSS fully loaded and parsed
           CSSOM is ready
           Browser continues parsing HTML

12. [360ms] Browser discovers JavaScript
           <script src="/js/app-bundle.js"></script>
           Starts fetching

13. [400ms] JavaScript bundle downloaded
           /js/app-bundle.js [400KB gzip]
           (Again, served from Melbourne edge)

14. [420ms] Browser decompresses and parses JavaScript
           React is parsed and loaded
           This is CPU-intensive; takes ~150ms on mid-range phone

15. [570ms] JavaScript execution starts
           React initializes
           ReactDOM.createRoot(document.getElementById('root'))
           React renders component tree into the "root" div

16. [650ms] React finishes initial render
           Page is visually complete and interactive

17. [660ms] Browser finishes layout and paint
           All pixels rendered to screen

18. [700ms] User sees: The Wool and Willow homepage
           with hero image, venue description, booking CTA

Total: ~700ms from typing URL to interactive page
(This is actually pretty good!)

Meanwhile in the background:
- Images start loading (deferred with loading="lazy")
- Analytics script loads
- Any third-party scripts (YouTube embeds, etc.)
```

---

## Key Takeaways

1. **Everything is a series of requests and responses** — Your browser is constantly asking for things, and servers are responding. Understanding this flow helps you debug.

2. **CDN edges are your friend** — Visitors in Melbourne hit the Melbourne edge, not a server in the US. This dramatically reduces latency.

3. **Static hosting is perfect for SPAs** — Your React app is built once and served as static files. This is fast, cheap, and reliable.

4. **HTTPS is transparent but critical** — Visitors don't think about certificates or encryption; they just see the green lock and trust you. Azure handles all of this automatically.

5. **Cache control is powerful** — By telling browsers and CDN edges how long to cache things, you balance freshness with speed.

6. **JavaScript parsing is often the bottleneck** — Network latency is solved by CDNs. Now your bottleneck is likely React bundle size and rendering performance. Optimize there.

7. **Images are heavier than code** — A single large image can weigh more than your entire React bundle. Serve responsive, compressed images.

8. **Monitoring matters** — Set up monitoring (Azure Application Insights, Sentry, DataDog) to catch performance issues before customers notice.

9. **Your visitors don't care about technology** — They care that the site loads fast, looks beautiful, and lets them book a venue easily. Everything in this document is a means to that end.

---

## Further Reading

- **How Browsers Work**: [HTML5 Rocks – How Browsers Work](https://www.html5rocks.com/en/tutorials/internals/howbrowserswork/)
- **HTTP Headers**: [MDN – HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)
- **Core Web Vitals**: [Google – Core Web Vitals](https://web.dev/vitals/)
- **Azure Static Web Apps**: [Microsoft Azure Documentation](https://learn.microsoft.com/en-us/azure/static-web-apps/)
- **Let's Encrypt**: [How Let's Encrypt Works](https://letsencrypt.org/how-it-works/)
