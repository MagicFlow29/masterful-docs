# Technical SEO

Comprehensive technical SEO was implemented on [Masterful-Web](https://github.com/MagicFlow29/Masterful-Web) to improve organic search visibility for masterful.app.

## Sitemap

A dynamic `sitemap.ts` generates an XML sitemap covering all public routes. The sitemap is automatically kept in sync as new pages are added.

**Included routes:**
- Home (`/`)
- Sessions (`/sessions`)
- Download (`/download`)
- Privacy Policy (`/privacy`)
- Terms of Service (`/terms`)
- Support (`/support`)

## robots.txt

A dynamic `robots.ts` file controls crawler access:

- **Allowed:** All public pages
- **Blocked:** `/admin/`, `/api/`, `/playground/`
- **Sitemap reference:** Points crawlers to the sitemap URL

## Structured Data (JSON-LD)

Multiple JSON-LD schemas are embedded for rich search results:

| Schema | Location | Purpose |
|--------|----------|---------|
| `Organization` | Root layout | Identifies MagicFlow/Masterful as an organization |
| `SoftwareApplication` / `MobileApplication` | Root layout | Marks the app for app-store style search results |
| `FAQPage` | FAQ sections | Enables FAQ rich snippets in search results |
| `Article` | Blog posts | Blog post rich results with author, date, images |

## Canonical URLs

Each page includes a `<link rel="canonical">` tag pointing to its definitive URL, preventing duplicate content issues across `www` and non-`www` variants.

## Open Graph and Twitter Cards

All pages include:

- `og:title`, `og:description`, `og:image`, `og:url`
- `twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`

These ensure rich previews when links are shared on social media.

## Meta Tags

Every page has:

- A descriptive `<title>` tag
- A `<meta name="description">` tag
- Viewport and charset meta tags

{% hint style="success" %}
The sitemap and robots.txt are dynamically generated — no manual updates needed when adding new public routes.
{% endhint %}
