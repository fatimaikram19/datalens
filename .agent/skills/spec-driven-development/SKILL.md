**Core Purpose:** Write specifications before coding to establish shared understanding and prevent rework.

**When to Apply:**
- New projects or features with unclear requirements
- Changes spanning multiple files or modules
- Architectural decisions needed
- Tasks exceeding 30 minutes

**The Four-Phase Workflow:**

1. **Specify** — Create a detailed specification document covering objective, tech stack, commands, project structure, code style, testing strategy, and boundaries. Surface assumptions immediately.

2. **Plan** — Develop a technical implementation roadmap identifying major components, dependencies, execution order, risks, and verification checkpoints.

3. **Tasks** — Decompose the plan into discrete, completable work items with acceptance criteria and verification steps.

4. **Implement** — Execute tasks sequentially using test-driven development practices.

**Essential Specification Elements:**

The document should address: what you're building and why, executable commands, directory organization, coding conventions (with examples), testing approach, and clear success metrics. Include assumptions like "This is a web application, not native mobile."

**Key Principle:** "The spec's entire purpose is to surface misunderstandings *before* code gets written." Reframe vague requirements as measurable success criteria rather than guessing at intent.

**Keeping Specs Current:** Update documentation when decisions, scope, or architectural choices change. Commit specs to version control alongside code.
