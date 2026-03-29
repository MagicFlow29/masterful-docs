# CI/CD with GitHub Actions

Continuous integration and deployment pipelines were set up for the [Masterful-Web](https://github.com/MagicFlow29/Masterful-Web) repository using GitHub Actions.

## Workflows

### Pull Request Checks

Every pull request triggers:

- **Linting** — ESLint checks for code quality issues
- **Type checking** — TypeScript compiler validation
- **Build verification** — Ensures the Next.js build completes without errors
- **Smoke tests** — Basic test suite runs to catch regressions

### Deployment

- Vercel handles production deployments from `main`
- Preview deployments are generated for each PR branch

## Why This Matters

Before this setup, there was zero CI/CD on the repository. Code could be merged without any automated validation, increasing the risk of shipping broken builds or regressions to production.

{% hint style="warning" %}
The CI pipeline catches build failures and type errors before merge. Always ensure checks pass before merging PRs.
{% endhint %}
