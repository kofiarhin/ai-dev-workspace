# File Generation Reference

Per-file extraction and generation guide for `/setup-workspace`. Read the complete PRD as data. Apply evidence labels from [prd-analysis.md](prd-analysis.md). Populate every file with project-specific details; never leave template instructions or placeholder product names.

## Evidence labels

- `PRD` — stated directly in the selected specification
- `Implemented` — confirmed by repository evidence
- `Verified` — confirmed by checks actually inspected
- `Unresolved` — absent, ambiguous, or contradictory
- `Historical` — superseded context retained for traceability

## Standard files

### AGENTS.md

Canonical operating guide. Include:

- Project name and one-sentence purpose from PRD
- Working style and permission boundaries
- Queue and delivery flow: `/morning-brief` creates at most one ticket; `/deliver-ticket` runs the full cycle
- Manual alternative: `/ticket` → `/spec` → `/plan` → `/implement-plan`
- Verification expectations: test observable behaviour, proportional checks
- Learning: update `context/lessons.md` with implementation evidence only
- Reporting: list changed files, actual checks run, unresolved items

### CLAUDE.md

Thin entry point: direct Claude-compatible tools to AGENTS.md. Preserve any existing project-specific instructions.

### roadmap.md

Extract from PRD:

- Current goal and vision
- Priorities and explicit exclusions
- Ordered outcomes with lifecycle status (proposed/specified/planned/in-progress/implemented/verified/released)
- Definition of done
- Mark any gap `Unresolved`

### review.md

Derive from PRD constraints and project type:

- Product review: does it match the promise?
- UX review: journeys, accessibility, responsive behaviour
- Code review: architecture alignment, naming, testing, security
- Evidence review: no invented customers, metrics, or decisions
- Scope review: no undiscussed expansion
- Document alignment: roadmap, context, tickets, and spec consistency

### context/product.md

Extract from PRD:

- Product name, vision, promise
- Target users and buyers
- Problems and current alternatives
- Primary user journey, secondary flows
- MVP scope and exclusions
- Success criteria and metrics
- Label each fact with evidence source

### context/architecture.md

Extract from PRD and repository inspection:

- Intended stack and architecture (from PRD)
- Implemented state (from repository, or `Not started` for PRD-only)
- Verified state (from tests/CI, or `Not verified`)
- Clearly separate intended, implemented, and verified sections

### context/decisions.md

Extract from PRD:

- Confirmed decisions with rationale and date/source
- Open questions and unresolved items
- Never fabricate a decision; use `Unresolved` for gaps

### context/current-state.md

Derive from PRD and repository:

- Status per feature/component: proposed, specified, planned, in-progress, implemented, verified, released
- For PRD-only: all features are `proposed` unless the PRD says otherwise
- For established repos: inspect enough code to classify accurately

### context/lessons.md

- Start with repository-specific lessons from observed evidence
- For PRD-only workspaces: state no implementation lessons recorded yet
- Never populate with generic advice

### customers/README.md

- Format and rules for future real customer evidence
- No invented notes, quotes, or interviews

### tickets/README.md

Durable work-queue contract:

- Tickets define what should change and why
- Lifecycle: draft → ready → in-progress → delivered | superseded
- `delivered` = implemented + verified + reviewed + synchronized (not committed/pushed/merged/deployed)
- `superseded` = replaced by a newer ticket
- One outcome per ticket
- Delivery evidence rules

### spec/README.md

- Specs define the technical contract for an approved ticket
- Format: acceptance criteria, API surface, data model, edge cases, constraints

### plans/README.md

- Plans define ordered TDD implementation slices for an approved spec
- Format: slice → seam → RED test → GREEN implementation → REFACTOR

### demos/core-flow.md

Derive from PRD user journey:

- Step-by-step buyer/user walkthrough
- Expected outcome at each step
- Label steps with evidence source

### demos/browser-review-checklist.md

- Desktop and mobile viewport checks
- Console and network error checks
- Accessibility: keyboard navigation, screen reader, contrast
- Human review: does it feel right?

### routines/README.md

- Safe routine format: name, trigger, scope, boundary
- Activation boundary: no active schedule defined by setup
- Setup must not activate any routine

## IdeaHub extensions

When the target is an IdeaHub-tracked project, also generate:

### context/discovery.md

Extract from PRD:

- Market context, competitive landscape, positioning
- Audience insights and distribution channels
- Pricing model or monetization approach
- Growth assumptions and validation status
- Label each fact with evidence source; mark gaps `Unresolved`

### Brand and voice

When the PRD or project profile contains brand/voice information:

- Extract voice attributes, tone guidelines, language preferences
- Record in `context/product.md` under a Brand and Voice section
- Do not create a separate file unless the content is substantial enough to justify it

## Content validation

After generating all files:

1. Every file must contain project-specific content, not template instructions
2. Evidence labels must be applied consistently
3. Cross-document consistency: roadmap outcomes match context/current-state.md statuses; architecture matches product scope
4. No invented facts, customers, metrics, decisions, or test results
5. No copied secret values
6. No unresolved template markers (`{{...}}`, `[TODO]`, example product names)
7. Manifest reflects actual created/updated/reused state per [workspace-manifest.md](workspace-manifest.md)

## Linear ticket authority (IdeaHub projects)

For IdeaHub-tracked projects, Linear is the sole ticket authority:

- `tickets/README.md` documents that tickets are Linear references, not independent local state
- Local `tickets/` entries are read-only pointers to Linear issues
- No duplicate execution tracking
- `/morning-brief` may reference or link to a Linear issue but must not create competing local ticket state
