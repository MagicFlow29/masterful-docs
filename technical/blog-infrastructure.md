# Blog Infrastructure

A blog system was built into [Masterful-Web](https://github.com/MagicFlow29/Masterful-Web) to support content marketing and improve organic search traffic.

## Architecture

The blog is built with Next.js and uses MDX for content authoring, allowing rich markdown with embedded React components.

### Routes

| Route | Purpose |
|-------|---------|
| `/blog` | Blog listing page with all published posts |
| `/blog/[slug]` | Individual blog post pages |

### Post Metadata

Each blog post includes frontmatter with:

- **title** — Post title (used in `<title>` tag and headings)
- **description** — Short summary (used in meta tags and listing cards)
- **date** — Publication date
- **author** — Author name
- **tags** — Categorization tags
- **featured image** — Hero image for the post

### RSS Feed

An RSS feed is automatically generated from published posts, enabling readers to subscribe via feed readers and syndication services.

## SEO

Blog posts are SEO-optimized with:

- `Article` JSON-LD structured data (title, author, datePublished, image)
- Open Graph and Twitter Card meta tags
- Canonical URLs
- Automatic inclusion in the sitemap

## Design

The blog matches the existing Masterful glassmorphism dark theme:

- Cyan/purple color palette
- Glass-effect card components
- Responsive layout for mobile and desktop
- Dark background with luminous accents

## Creating a Post

1. Create a new `.mdx` file in the blog content directory
2. Add frontmatter (title, description, date, author, tags)
3. Write the post content in MDX
4. The post automatically appears on `/blog` and in the RSS feed

{% hint style="info" %}
A placeholder "Hello World" post was created to validate the pipeline end-to-end.
{% endhint %}
