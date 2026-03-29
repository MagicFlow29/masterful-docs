# Test Coverage

A testing framework was added to [Masterful-Web](https://github.com/MagicFlow29/Masterful-Web) to cover critical user paths. The repository previously had zero tests.

## Framework

Tests use **Vitest** (or Jest, depending on configuration) with React Testing Library for component testing.

## What Is Tested

### Landing Page

- Page renders without crashing
- Key content elements are present
- Navigation links work correctly

### Session Sharing

- Session sharing flow functions correctly
- Shared session URLs resolve properly

### API Routes

- API endpoints return expected response codes
- Response payloads match expected schemas

### SEO Meta Tags

- Pages include correct `<title>` tags
- Open Graph meta tags are present
- Twitter Card meta tags render correctly
- JSON-LD structured data is valid

## Running Tests

```bash
# Run all tests
npm run test

# Run with coverage report
npm run test -- --coverage

# Run in watch mode during development
npm run test -- --watch
```

{% hint style="info" %}
Tests run automatically on every PR via the CI/CD pipeline. See [CI/CD with GitHub Actions](ci-cd.md) for details.
{% endhint %}
