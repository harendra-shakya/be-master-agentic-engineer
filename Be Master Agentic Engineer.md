
**Do these courses.**

- [AI Coder: Complete Claude Code & Coding Agents Course](https://www.udemy.com/course/ai-coder-from-vibe-coder-to-agentic-engineer/).
- [AI Engineer Agentic Track: The Complete Agent & MCP Course](https://www.udemy.com/course/the-complete-agentic-ai-engineering-course/?couponCode=CP260518SUMMXIN).

**Master System Design.**

- [System Design Explained: APIs, Databases, Caching, CDNs, Load Balancing & Production Infra - YouTube](https://www.youtube.com/watch?v=adOkTjIIDnk).

**Developing in Agentic AI Systems.**

- [Study guide for Exam GH-600: Developing in Agentic AI Systems \| Microsoft Learn](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/gh-600).

**Senior Engineer Claude skills.**

- [mattpocock/skills](https://github.com/mattpocock/skills).
	- Do TDD. Develop vertically.

**Watch these** 

- [Full Walkthrough: Workflow for AI Coding — Matt Pocock - YouTube](https://www.youtube.com/watch?v=-QFHIoCo-Ko).
- ["Software Fundamentals Matter More Than Ever" — Matt Pocock - YouTube](https://www.youtube.com/watch?v=v4F1gFy-hqg).
- [LIVE: Watch me build a brand-new project from scratch - YouTube](https://www.youtube.com/watch?v=K-mA3MZ_EzU).


**Claude.md** 

```
# CLAUDE.md
 

## Start here

  

- **[AGENTS.md](./AGENTS.md)** — the primary spec: project vision, tech stack, architecture, DB schema, **coding standards, API conventions, and the testing philosophy**. Read before writing code.

- **[docs/README.md](./docs/README.md)** — full map of the `docs/` folder.

  

## Definition of done (verification)

Preview and tests do different jobs — **do both.** Iterate in the preview/running app for "does it look and work right?", **then** land a durable **E2E (`e2e/`)** or **integration (`*.int.test.ts`)** test before calling a user-facing change done. Report both signals honestly — "verified in preview" alone is a manual smoke check, **not** coverage. Full rule: [AGENTS.md → Testing](./AGENTS.md). Live status: [docs/testing-tracker.md](./docs/testing-tracker.md).

  
## Source-of-truth docs (by topic)

| Topic | File | Read / update it when… |

## Keeping docs alive (so they don't rot)

The goal is that any of the files above can be trusted on sight. Rules:

1. **Update-with-change, same PR.** A code change that affects a doc updates that doc in the *same* commit — not "later." Specifically:

   - add/remove/relocate tests → update **testing-tracker.md**
   - port or wire a feature → append to **prototype-migration.md**
   - change schema, conventions, or API contracts → update **AGENTS.md**

2. **One source of truth.** Each fact lives in exactly one doc. CLAUDE.md and READMEs only *link*; they never restate. If you're tempted to copy a fact, link instead.

3. **No rotting — refresh or archive.** If a doc is outdated, fix it or move it to `docs/archive/` with a one-line note. Never leave a stale doc in place implying it's current.

4. **Point-in-time docs stay labelled.** Reviews, audits, and one-off plans are snapshots — date them and don't treat them as living truth. They live in [`docs/archive/`](./docs/archive/) (e.g. the pre-peak `DESIGN.md`, the halted 16-phase plan, old code reviews). Treat everything under `docs/archive/` as **history, not current**.
```

**AGENTS.md**

```
## Coding Standards

### General

- Use the latest stable versions of all libraries and their idiomatic APIs — do not reach for older patterns when a better one exists today
- Keep it simple: never over-engineer, always simplify, no unnecessary defensive programming, no extra features beyond what the task requires
- No emojis anywhere in code, comments, or documentation
- When hitting an issue: identify the root cause before attempting a fix — do not guess; prove with evidence, then fix the root cause
- TypeScript strict mode — no `any`, no implicit `any`
- No barrel `index.ts` re-exports that create circular deps
- Prefer `const` functions over `function` declarations at module scope
- All async functions must handle errors explicitly — no unhandled promise rejections
```
