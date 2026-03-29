# Masterful-Web Audit and Fixes

An initial audit of the [Masterful-Web](https://github.com/MagicFlow29/Masterful-Web) repository identified and resolved several critical issues left over from an earlier product pivot.

## What Changed

### README Overhaul

The repository README still referenced "Izome" (the pre-pivot product name). It was rewritten to accurately describe Masterful as an adaptive meditation app, including correct feature descriptions, tech stack, and setup instructions.

### Crypto Code Cleanup

Unused dependencies from the previous crypto-focused product were removed:

- **Removed packages:** `chart.js`, `cryptocurrency-icons`, `react-chartjs-2`
- **Removed assets:** 7 wallet provider images
- **Cleaned config:** Removed `cryptoicons.org` and `assets.coingecko.com` from `next.config.ts` image domains

### Sitemap

Added a dynamic `sitemap.ts` that generates entries for all public routes:

- `/` (home)
- `/sessions`
- `/download`
- `/privacy`
- `/terms`
- `/support`

### robots.txt

Added a dynamic `robots.ts` that blocks crawlers from internal routes:

- `/admin/`
- `/api/`
- `/playground/`

### JSON-LD Structured Data

Added `MobileApplication` schema markup in the root layout, making the app discoverable to search engines as a mobile application.

### Firebase Analytics

Added a page-view tracking component that wraps the existing Firebase configuration and calls `logEvent` on route changes.

## Notes

- Historical design documents in `docs/plans/` that reference "Izome" were left as-is (not user-facing).
- A pre-existing `useContext` SSR error in `/appDiscover` was identified but is tracked separately.

{% hint style="info" %}
Commit: [3cc2466](https://github.com/MagicFlow29/Masterful-Web/commit/3cc2466)
{% endhint %}
