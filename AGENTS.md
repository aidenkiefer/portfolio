# Portfolio (aidenkiefer.com)

Personal portfolio and services site: Next.js App Router, MDX content, data-driven pages, Vercel deploy; AI chatbot with RAG documented in `docs/chatbot-feature.md`.

## How to work

- **Bounded runs:** Every task is a ticket. Edit only Allowed Files listed in the ticket.
- **Targeted reads:** Max 8 file reads, 6 grep/glob, 12 tool calls per ticket. Stop and ask if you need more.
- **Repo rules:** See root `CLAUDE.md` for this repository’s non-negotiable agent behavior (implementation-only defaults, scope, skills).
- **Specs once:** Read spec once per session → Spec Summary → run tickets from summary.
- **Lazy-load skills:** Ticket names the skill pack. Do not load the full skill registry.

## Hard constraints

- Follow root `CLAUDE.md`: no scope creep beyond ticket; no git/GitHub commands; skills only when mandatory in ticket; typically no shell unless ticket overrides.

## Where to look

- **Workflow:** `docs/workflow/workflow.md`
- **Specs:** `docs/plans/specs/`
- **Tickets:** `docs/plans/tickets/`
- **Progress:** `docs/plans/PROGRESS.md`
- **Design / UX refs:** `docs/design-guidelines.md`, `docs/design-refinement.md`
- **Structure:** `docs/index.md`

## Frontend design and UX

- For UI work, read the product brief, DESIGN.md if present, and neighboring screens. Identify the user, next decision and completion signal. Preserve working behavior, brand assets and established conventions.
- **Frontend work:** For UI design, implementation, copy, accessibility or UX review, automatically include `frontend-review` in the ticket and read `docs/workflow/frontend-review/SKILL.md` before work, even if omitted. Count it as one domain skill. Replace optional design packs as needed to stay within budget. Capture the current journey before redesigning. Keep local fixes local.
- Build around real content and actions. Never fabricate testimonials, metrics, availability or system guarantees. Label sample data.
- Choose layout by task. Align comparable data, group related content and reserve emphasis for decisions. Justify new visual patterns through content, interaction or brand. Avoid automatic hero sections, card grids, badges and decorative effects.
- Reuse existing tokens and accessible primitives. Extract shared behavior when the contract is clear. Avoid speculative variants and dependencies.
- Write concrete labels and recovery instructions. Cover relevant loading, empty, error, success and permission states. Preserve safe input and navigation context.
- Plan compact touch and wide keyboard paths. Adapt to available space. Keep actions accessible without hover or gesture alone.
- Target WCAG 2.2 AA on web and follow native platform guidance. Check semantics, focus, contrast, zoom, reflow, targets and reduced motion.
- Use available renders and interaction evidence to assess the main task and recovery. Leave verification runs to the user. Report evidence, meaningful tradeoffs and untested behavior. Never imply a visual or device check ran when it did not.
