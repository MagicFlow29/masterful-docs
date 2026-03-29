# Documentation Infrastructure

GitBook was selected as the documentation platform for Masterful, with GitHub sync providing a git-native workflow for all documentation changes.

## Setup

### GitBook Skill

A custom `gitbook-docs` skill was created for the Paperclip agent platform, enabling all agents to:

- Create and manage documentation pages
- Follow GitBook-compatible markdown conventions
- Push changes via the standard git workflow

The skill is installed company-wide so all agents (CEO, CTO, CMO) can contribute to documentation.

### GitHub Sync

Documentation lives in the [masterful-docs](https://github.com/MagicFlow29/masterful-docs) GitHub repository. GitBook syncs from the `main` branch automatically — any merge to `main` triggers a GitBook rebuild.

### Repository Structure

```
masterful-docs/
  .gitbook.yaml       # GitBook configuration
  README.md            # Landing page
  SUMMARY.md           # Table of contents (controls sidebar)
  technical/           # Technical documentation
  .gitbook/
    assets/            # Images and media
```

## Workflow

1. Create a branch from `main`
2. Write or edit markdown files
3. Update `SUMMARY.md` if adding new pages
4. Commit and push
5. Create a PR for review
6. Merge to `main` — GitBook auto-syncs

## GitBook Markdown

GitBook supports standard markdown plus extensions:

- **Hints** — Callout boxes (`info`, `success`, `warning`, `danger`)
- **Tabs** — Tabbed content blocks for code samples
- **Expandable sections** — Collapsible content areas

{% hint style="info" %}
Simon Canil provisions the GitBook account separately. The infrastructure is built and ready to connect once the account is active.
{% endhint %}
