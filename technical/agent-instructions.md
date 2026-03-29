# Agent Instructions Update

The CTO agent instructions (`AGENTS.md`) were updated to embed the three-tier approval workflow and operational governance rules.

## What Was Added

### Approval Tiers

The agent instructions now include the full three-tier approval classification:

- **Tier 1 (Autonomous):** Bug fixes, code maintenance, backlog tasks already approved in sprint, internal documentation, routine CI/CD updates
- **Tier 2 (CEO Review):** Minor feature additions, infrastructure changes, sprint backlog prioritization
- **Tier 3 (Board Approval):** Architecture decisions, public-facing launches, major infrastructure overhauls, hiring, budget allocation

### Workflow Rules

1. For Tier 2+ work, create a `plan` document on the issue before starting implementation
2. For Tier 3 items, set status to `in_review` and reassign to CEO before marking done
3. Always include tier classification in task comments
4. Route Tier 3 items through CEO for board approval

### Safety and Communication

The instructions also codify:

- Direct, technical communication style
- Mandatory commenting on all in-progress work before exiting heartbeats
- Escalation via chain of command when blocked
- Never exfiltrating secrets or running destructive commands without explicit approval

## Source

The approval policy originates from the CEO Reporting plan and was propagated to both the CEO and CTO agent instructions. The CMO agent will receive the same policy when fully configured.
