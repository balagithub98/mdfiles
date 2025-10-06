# 🧭 SEO Master Prompt (v9.0)

This document consolidates all SEO knowledge and practices from previous versions into one unified, hierarchical structure — designed for **Next.js projects** but adaptable to any web application.

---

## ⚙️ 1. SEO Foundations (One-Time Setup)

### Purpose
Set a solid baseline for SEO readiness — defining metrics, analytics, and core tracking configurations.

### ✅ Goals & Baselines
- Define **KPIs (Key Performance Indicators)** — e.g., clicks, conversions, sign-ups.
- Record **baseline metrics** from:
  - **GSC (Google Search Console)** – impressions, clicks, index stats.
  - **GA4 (Google Analytics 4)** – traffic, user behavior.

### ✅ Crawlability
```
User-agent: *
Disallow:
Sitemap: https://example.com/sitemap.xml
```
- Ensure correct **HTTP status codes**: `200`, `301`, `404`, `410`.

### ✅ Indexability
- Add unique `<title>` and `<meta name="description">` tags.
- Use `<link rel="canonical" href="https://example.com/preferred-url/" />`.

### ✅ Information Architecture
- Use clean, lowercase, hyphenated URLs.
- Create logical hierarchy (categories → details).
- Implement breadcrumbs.

### ✅ Sitemap
- Generate an **XML sitemap** (`/sitemap.xml`).
- Link it in `robots.txt`.

### ✅ Core Performance & Mobile
- Focus on **Core Web Vitals (CWV):**
  - LCP < 2.5s
  - INP < 200ms
  - CLS ≈ 0
- Enable compression, caching, and CDN.

---

## 🧠 2. On-Page SEO (HTML-Level Optimization)

### a. Meta Tags
```tsx
import Head from 'next/head'

<Head>
  <title>Page Title | Brand</title>
  <meta name="description" content="Keyword-optimized summary" />
  <meta name="robots" content="index, follow" />
</Head>
```

### b. Open Graph (OG) & Twitter
```html
<meta property="og:title" content="Title" />
<meta property="og:description" content="Description" />
<meta property="og:image" content="/og-image.png" />
<meta name="twitter:card" content="summary_large_image" />
```

### c. Structured Data (JSON-LD)
```html
<script type="application/ld+json">
{
 "@context": "https://schema.org",
 "@type": "Article",
 "headline": "Title",
 "author": "Author Name",
 "publisher": "Brand"
}
</script>
```

### d. Headings
- One `<h1>` per page.
- Logical `<h2>`, `<h3>` hierarchy.

---

## 📄 3. Content SEO

### a. Keyword Optimization
- Map one primary + two secondary keywords.
- Use naturally in title, headings, and body.

### b. Internal Linking
```tsx
<Link href="/blog/post">Read More</Link>
```
- Use descriptive anchor text.
- Avoid orphan pages.

### c. Content Freshness
- Update content quarterly.
- Add data, stats, and FAQs.

---

## 🧱 4. Technical SEO

### a. Crawling & Indexing
- Fix 404s, broken links.
- Maintain robots.txt and sitemap.xml.
- Validate in GSC.

### b. Rendering Strategy
- Prefer **SSR / SSG / ISR**.
- Avoid client-only rendering for key content.

### c. Metadata Automation
- Use Next.js `generateMetadata` API.
- Include title, description, canonical, OG, Twitter.

### d. Structured Data
- Implement Organization, Article, and BreadcrumbList schemas.

### e. Core Web Vitals
| Metric | Target |
|---------|---------|
| **LCP** | < 2.5s |
| **CLS** | < 0.1 |
| **INP** | < 200ms |

### f. Accessibility
- Single `<h1>`.
- Alt text on images.
- ARIA roles and descriptive links.

### g. Security & Canonicalization
- Enforce HTTPS.
- Redirect non-www → www.
- Add canonical links.

---

## 🧩 5. Technical SEO (Next.js Specific)

### Rendering
- Use **SSR**, **SSG**, or **ISR** as appropriate.

### Routing
- Clean, descriptive URLs.
- Add canonical tags.
- Handle redirects in `next.config.js`.

### Metadata
- Use `generateMetadata` or `<Head>` for titles, descriptions, OG, and Twitter.

### Schema
- Add Article, Product, Organization, Breadcrumb schemas.

### Sitemap & Robots
- Use **next-sitemap**.
- Add `robots.ts` for rules + sitemap.

### Middleware & Headers
- Use middleware for canonical redirects.
- Define security headers in `vercel.json`.

---

## 🚀 6. Performance SEO

### Tools & Practices
- Use **next/image**, **lazy loading**, **dynamic imports**.
- Compress, cache, and preload assets.
- Optimize **Core Web Vitals** via Lighthouse.

---

## 🏗️ 7. Local & Off-Page SEO

### Local SEO
- Optimize **Google Business Profile (GBP)**.
- Maintain **NAP** consistency.
- Gather reviews.

### Off-Page
- Build backlinks and guest posts.
- Monitor brand mentions.
- Track referring domains and disavow spam.

---

## 🧱 8. Next.js SEO Implementation Blueprint

| File | Purpose |
|------|----------|
| `lib/seo/site.config.ts` | Base configuration |
| `lib/seo/metadata.ts` | Metadata builder |
| `lib/seo/jsonld.ts` | JSON-LD helpers |
| `app/layout.tsx` | Default metadata + schema |
| `app/robots.ts` | Robots rules |
| `app/sitemap.ts` | Sitemap generator |
| `middleware.ts` | Canonical redirects |
| `vercel.json` | Security headers |

### Assets
`/public/logo.png`, `/public/og-default.png`

### Checklist
1. Update config.
2. Replace assets.
3. Set env vars.
4. Deploy.
5. Verify sitemap + robots.txt.
6. Submit to GSC.

### Staging
```
NEXT_PUBLIC_ROBOTS=noindex
```

---

## 🧱 9. SEO Quick-Start Checklist

1️⃣ Create clean routes  
2️⃣ Add unique metadata  
3️⃣ Add JSON-LD structured data  
4️⃣ Add heading IDs for jump links  
5️⃣ Add internal links  
6️⃣ Generate sitemap + robots.txt  
7️⃣ Optimize speed + mobile  
8️⃣ Submit to GSC  
9️⃣ Monitor & improve

---

## 🧩 10. Version Log

| Version | Summary |
|----------|----------|
| 1.0 | Foundations & On-Page |
| 2.0 | Technical Enhancements |
| 3.0 | Performance & Local |
| 4.0 | Off-Page SEO |
| 5.0 | Quick Start Checklist |
| 6.0 | Next.js Implementation |
| 7.0 | Framework SEO |
| 8.0 | HTML & Content SEO |
| 9.0 | Unified Version |

---

🆕 **Added (v9.0)**  
- Full consolidation of framework + HTML SEO.  
- JSON-LD, metadata automation, and performance best practices.

🚫 **Excluded**  
- None (all unique points retained).
