---
status: accepted
date: 2026-03-19
---

# Deliver Sources UI changes as stacked, small PRs

## Context and Problem Statement

The Sources UI and on-prem integration touch multiple packages and hosts. The team wants reviewable increments without a single huge change set. How should we structure delivery?

## Considered Options

- **Stacked PRs** with small, separate PRs per slice
- One large PR containing the full feature

## Decision Outcome

Chosen option: **stacked PRs** with small, separate PRs per slice, because the team avoids large PRs and reviewers need digestible chunks.

### Consequences

- Good, because feedback lands per slice and risk is easier to reason about.
- Bad, because branch management and rebasing across stacks add coordination overhead (tracked in implementation plans).
