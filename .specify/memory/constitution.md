<!--
SYNC IMPACT REPORT
==================
Version change: (unversioned template) → 1.0.0
Added sections: All (initial ratification from template)
Modified principles: N/A (first version)
Removed sections: N/A
Templates updated:
  - .specify/templates/plan-template.md ✅ reviewed, no changes required
  - .specify/templates/spec-template.md ✅ reviewed, no changes required
  - .specify/templates/tasks-template.md ✅ reviewed, no changes required
Follow-up TODOs: None — all placeholders resolved from repo context
-->

# Lifestyle Circle App Constitution

## Core Principles

### I. Calm-First UX (NON-NEGOTIABLE)
Every feature MUST reinforce a calm, supportive, non-competitive experience.
- UI copy MUST use gentle, encouraging language — never performance-based framing
- Interactions MUST be lightweight and optional (reactions, comments, photos)
- No gamification, streaks, leaderboards, or social pressure mechanics
- Color palette, spacing, and motion MUST remain soft and unhurried
- Rationale: The app's core value is emotional safety within private wellness circles. Any feature that introduces anxiety or comparison undermines the product's purpose.

### II. Privacy by Default
User data MUST be private unless the user explicitly opts in to sharing.
- All content is scoped to a circle — no cross-circle visibility without explicit consent
- Photo uploads MUST have EXIF metadata stripped client-side before storage
- Any cross-circle or public sharing feature MUST require a clear, affirmative opt-in flow
- Analytics MUST be aggregate and anonymized — no individual behavioral exposure
- Rationale: Trust is the foundation of a private wellness circle. A single privacy violation can destroy the community.

### III. Adapter-Driven Architecture
The service layer MUST remain decoupled from any specific storage or backend implementation.
- All data access MUST go through a `DataAdapter` interface
- Components and hooks MUST NOT directly access localStorage, fetch, or any storage API
- Swapping `LocalStorageAdapter` → `BackendAdapter` MUST require zero changes to business logic
- New adapters MUST implement the full `DataAdapter` interface before use
- Rationale: The MVP uses local storage; production will use a backend. Tight coupling now means expensive rewrites later.

### IV. Optimistic UI with Graceful Rollback
All user-initiated mutations MUST apply optimistically and handle failures gracefully.
- UI MUST reflect the user's action immediately — no waiting spinners for writes
- Every optimistic update MUST have a corresponding rollback path on failure
- Errors MUST be surfaced calmly — no alarming error states, no data loss
- Rationale: Perceived responsiveness is critical to the calm UX. Laggy interactions break the flow.

### V. Simplicity Over Premature Optimization
Features MUST be built to the current scale requirement, not a hypothetical future one.
- MVP targets 5–20 users per circle — solutions MUST match that scope
- Pagination, caching, and real-time features are introduced only when scale demands it (per roadmap phases)
- YAGNI: no infrastructure added speculatively
- Rationale: Over-engineering the MVP delays validation and adds maintenance burden with no user benefit.

## Technical Constraints

React 18 with TypeScript is the frontend stack. The service layer uses the adapter pattern with `LocalStorageAdapter` for MVP and `BackendAdapter` for production. Images are compressed and EXIF-stripped client-side. Base64 encoding is acceptable for MVP only — cloud storage (S3/Cloudinary) is required before Phase 2 launch.

Character limits (140 chars for notes and comments) are product constraints and MUST NOT be relaxed without a product decision. They enforce brevity and thoughtfulness.

All new TypeScript types MUST be defined in `src/types/` before implementation. No inline type definitions in components or services.

## Development Workflow

All new features MUST follow the spec-driven flow: `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → `/speckit.implement`.

Code review MUST verify:
1. No direct storage access outside adapters
2. Calm UX language in all user-facing copy
3. Privacy constraints respected (no cross-circle data leakage)
4. Optimistic update pattern applied to all mutations
5. TypeScript types defined before implementation

Phase gates from the roadmap MUST be respected — Phase 2 features (auth, backend) are not built during Phase 1 MVP validation.

## Governance

This constitution supersedes all other development guidelines. Amendments require:
1. A documented rationale for the change
2. Version bump per semantic versioning rules (MAJOR: principle removal/redefinition, MINOR: new principle or section, PATCH: clarification or wording)
3. Update to this file and a commit referencing the new version

All PRs MUST be checked against these principles before merge. Complexity MUST be justified against the current phase requirements.

**Version**: 1.0.0 | **Ratified**: 2026-04-16 | **Last Amended**: 2026-04-16
