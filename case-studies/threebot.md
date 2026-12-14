# Threebot — building the tools I use

**Open-source contribution · November–December 2026**

[Upstream repository](https://github.com/swk-tools/threebot) · [Merged contributions](https://github.com/swk-tools/threebot/pulls?q=is%3Apr+is%3Amerged+author%3Acristianbdev)

## Context

Threebot is an open-source platform for personal AI agents built on T3 Code. I run my own agents on a self-hosted installation, and the product is part of my daily workflow. This gives me a direct way to identify friction, explore possible improvements and test changes in a real context.

My role in these contributions combines product definition, UX/UI, AI-assisted implementation and collaboration with upstream maintainers. I work with specialized AI agents, but I am responsible for what I propose under my name.

## Selected work

### 1. Rooms — from individual agents to collaborative conversations

**Problem.** Working with several agents often requires passing information between separate conversations.

**Contribution.** I proposed and contributed a Rooms foundation and a conversation engine supporting addressed agents, parallel panels and sequential roundtables. The design builds on existing T3 threads rather than introducing a separate execution system.

**Evidence.** [PR #53 — foundation](https://github.com/swk-tools/threebot/pull/53) · [PR #54 — conversation engine](https://github.com/swk-tools/threebot/pull/54)

**What I learned.** The upstream review strengthened permission boundaries, validation, message delivery and concurrency. Multi-agent features need explicit execution and lifecycle semantics as much as a clear interface.

### 2. Skills — portability across agent harnesses

**Problem.** Skills stored in harness-specific directories can disappear from a Bot's effective configuration when switching between harnesses.

**Contribution.** A canonical per-Bot skills folder, managed projections across harnesses, conflict-aware synchronization and a shared skill library. The UI makes synchronization state and available actions visible.

**Evidence.** [PR #265 — cross-harness projection](https://github.com/swk-tools/threebot/pull/265) · [PR #311 — shared skill library](https://github.com/swk-tools/threebot/pull/311)

**What I learned.** Portability requires protecting user-owned files, handling platform differences and providing a clear recovery path when synchronization cannot safely proceed. The maintainer also added hardening to the shared-library implementation.

### 3. Importers — more control during migration

**Problem.** Moving an existing agent setup between platforms should not require importing everything indiscriminately.

**Contribution.** Work on selected-Bot import budgets, complete skill folders, and per-Bot selection of skills and memory files. The import dialog provides previews and selection controls while the server enforces limits and rejects stale selections.

**Evidence.** [PR #341 — selected-Bot budgets](https://github.com/swk-tools/threebot/pull/341) · [PR #350 — full skill folders](https://github.com/swk-tools/threebot/pull/350) · [PR #363 — granular import selection](https://github.com/swk-tools/threebot/pull/363)

**What I learned.** A good migration experience needs predictable behavior, visible limits, accessible interaction and safe handling of local files. Upstream review added further edge-case fixes before merging.

### 4. UX — making system behavior understandable

Two smaller contributions illustrate my approach to product quality.

- [PR #240 — memory snapshot transparency](https://github.com/swk-tools/threebot/pull/240): shared limit measurement, visible usage and warnings when content will not reach a new session.
- [PR #220 — partial quote replies](https://github.com/swk-tools/threebot/pull/220): more focused replies, mobile-friendly selection, and navigation back to the original message.

I care about these details because agent software should make it easier to understand and control what is happening, not simply expose more functionality.

## Outcome and next steps

These changes were merged upstream through collaboration with the maintainers. As of December 14, 2026, my GitHub search returned 56 merged PRs across Threebot. The linked PRs document the implementation, tests, reviewer feedback and changes made before merging; they are a more useful record than a claim of individual authorship over every final line.

My ongoing focus is making contributions easier to review, improving verification before submission and continuing to use real product friction as the starting point for improvements.

[Back to my profile](../README.md)
