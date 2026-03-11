# Testetsetse - Build Instructions

## Project Overview

Build a lead capture website for **Testetsetse**.
The site will be hosted at `testetsetse.com`.

## Specifications

| Attribute | Value |
|-----------|-------|
| Framework | Next.js |
| Hosting | Vercel |
| Industry | tests |
| Design Style | Minimalism |
| Color Scheme | Ocean |

## Website Description

tetestes

## Target Audience

test

## Service Areas

This business serves the following locations:

- test

## Products & Services

Feature these products/services on the website:

- test

## Lead Capture Form

Include a contact form with the following fields:

- **Email** (email) **(required)**
- **Last Name** (text) **(required)**
- **Phone** (phone) **(required)**
- **Quantity** (number) **(required)**
- **Address** (text) **(required)**
- **City** (text) **(required)**
- **Product** (text) **(required)**
- **Service** (text) **(required)**
- **State** (text) **(required)**
- **Zip** (text) **(required)**
- **First Name** (text) **(required)**
- **Dimensions** (text)
- **Company** (text)
- **Message** (textarea)

## SEO Keywords

Optimize for: test

## SEO, AI Search, and Performance Requirements

Treat SEO, AI search visibility, and site speed as core build requirements, not optional enhancements.

### Required Workflow

- Infer the business goals, search intent, ideal customer, geography, and conversion actions before writing pages.
- Research and map likely primary, secondary, and long-tail keywords to individual pages and content clusters.
- Plan the website as a clear architecture with core conversion pages, supporting pages, and resource content.
- Prefer static pages and lightweight implementations unless dynamic behavior clearly improves UX or conversion rate.

### SEO & AI Search Rules

- Each page should have a unique target keyword, clear search intent, H1, title tag, meta description, URL slug, CTA, and internal link suggestions.
- Create answer-first sections near the top of pages so both users and AI answer engines can extract the key takeaway quickly.
- Use semantic HTML, clear heading hierarchy, FAQ-ready sections, entity-rich copy, and schema opportunities where relevant.
- Avoid thin pages, duplicate pages, and generic marketing fluff. Content should be specific, useful, and differentiated.

### Content Strategy Requirements

- Recommend pillar pages, supporting cluster pages, FAQs, guides, comparison pages, glossary/resource pages, and other authority-building content where relevant.
- Include practical, helpful content that explains tradeoffs, answers common questions, and solves real user problems.
- Every core commercial page should have related supporting content that strengthens topical authority.

### Internal Linking Requirements

- Suggest intentional internal links between homepage, service/product pages, supporting resources, FAQs, and conversion pages.
- Each important page should include links to parent topics, related subtopics, and next-step conversion pages.

### Technical Performance Requirements

- Optimize for fast loading, crawlability, and maintainability.
- Minimize JavaScript, optimize images, lazy load non-critical media, and keep Core Web Vitals strong.
- Use static generation by default and only introduce client-side interactivity where it materially improves the experience.

### Expected Output

- Include a sitemap, page-by-page SEO/content brief, internal linking plan, content cluster recommendations, and technical SEO/performance notes.

## 1db Lead Capture Integration

All form submissions must be sent to the 1db API.

```bash
# Environment Variables
DB_API_KEY=<your-api-key>
DB_API_ENDPOINT=https://gallant-goshawk-513.convex.site
DB_FORM_SLUG=testetsetse-contact
```

```typescript
// Form submission handler
const response = await fetch(`${process.env.DB_API_ENDPOINT}/v1/leads`, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-API-Key': process.env.DB_API_KEY,
  },
  body: JSON.stringify({
    formSlug: process.env.DB_FORM_SLUG,
    data: formData,
  }),
});
```

**CSP Note:** If your site uses Content Security Policy, add `connect-src https://*.convex.site;` to allow form submissions.

**API Details:**
- CORS enabled for all origins (browser-side JS works without proxy)
- Rate limits: 100 req/min per API key, 50 req/min per IP
- Error responses include `error`, `code`, and `details` fields
- On 429 (rate limit), check `Retry-After` header for wait time
- Field names auto-normalize to snake_case (`firstName` → `first_name`)