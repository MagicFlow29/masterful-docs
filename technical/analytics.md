# Web Analytics and Performance Monitoring

Analytics and performance monitoring were added to [Masterful-Web](https://github.com/MagicFlow29/Masterful-Web) to provide visibility into user traffic and site performance.

## Analytics

### Firebase Analytics

A page-view tracking component integrates with the existing Firebase configuration. It automatically logs a `page_view` event on each route change using Next.js router events.

### Privacy

The analytics setup is privacy-friendly:

- Uses existing Firebase infrastructure (no additional third-party scripts)
- Respects user privacy preferences
- No cookie consent banner required for basic analytics

## Performance Monitoring

### Core Web Vitals

The following metrics are tracked:

| Metric | What It Measures |
|--------|-----------------|
| **LCP** (Largest Contentful Paint) | How fast the main content loads |
| **FID** (First Input Delay) | How responsive the page is to user interaction |
| **CLS** (Cumulative Layout Shift) | How stable the visual layout is during loading |

### Vercel Speed Insights

If deployed on Vercel, Speed Insights provides real-user performance data directly in the Vercel dashboard.

## Error Tracking

Basic error tracking captures client-side JavaScript errors and unhandled promise rejections, providing visibility into runtime issues affecting users.

{% hint style="info" %}
Before this setup, the site had zero analytics — completely blind on traffic patterns, user behavior, and performance issues.
{% endhint %}
