---
name: contextcheck
version: 0.1.0
description: |
  Check code changes against a specific company's known engineering patterns, compliance
  requirements, stack conventions, and product decisions. Uses research context from
  gbrain or local research/<company>/ files (output of /research skill). Catches
  mismatches before they become review comments. Use when working at or with a specific
  company. Especially useful for work trials, takehomes, contracted work, or shipping
  PRs at a company you've researched. Pairs naturally with /prodcheck and /seccheck —
  run all three with --all for the full pre-submit pass.
triggers:
  - contextcheck
  - context check
  - does this fit their stack
  - check against company context
  - company alignment check
  - is this aligned with their patterns
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
---

# contextcheck — Company Context Alignment Check

## What it does

Loads known context about a target company (from gbrain research, local `research/<company>/` files, or provided context) and checks your code changes against their stack conventions, compliance posture, product patterns, team culture, and known architectural decisions.

Catches mismatches like:
- "you used Flask but they're a FastAPI shop"
- "you logged raw content but they're HIPAA certified"
- "you wrote this connector in JS but all their connectors are Python"
- "you used a class hierarchy but their codebase is functional-first"

## Inputs

- **`contextcheck <company>`** — loads research from `./research/<company>/` or gbrain
- **`contextcheck --file <path>`** — use a specific context file
- **`contextcheck`** (no args) — tries to auto-detect target company from:
  1. `package.json` author/homepage field
  2. `git remote get-url origin` (if it points at a company-owned org)
  3. Most recent git log entries referencing a company name
  4. If still unsure, prompts you to specify
- **`contextcheck --save`** — appends the report to `research/<company>/ALIGNMENT_HISTORY.md` so you can track how your alignment improved over the project
- **`contextcheck --all`** — chains `/prodcheck` → `/seccheck` → `/contextcheck` for a full pre-submit gauntlet. Prints all three reports in order with a combined verdict at the bottom.
- **`contextcheck --quiet`** — only print findings (skip the green PASS rows). Useful when you want signal-only output.

## Workflow

### Step 1: Load company context

Check sources in this order. State which one(s) you used and how recent the data is.

1. **Local research folder**: read `./research/<company>/CONTEXT.md`, `TECH.md`, `HIRING.md`, `TEAM.md`. These come from `/research <url>`.
2. **gbrain** (if no local files OR to enrich): run
   ```
   mcp__gbrain__search { query: "<company> tech stack OR engineering" }
   mcp__gbrain__search { query: "<company> compliance OR HIPAA OR SOC2" }
   mcp__gbrain__search { query: "<company> connector OR architecture OR pattern" }
   ```
   Look for pages slugged `companies/<company>/*` and read them.
3. **Sparse context fallback**: if you found <2 sources, tell the user explicitly: "Context for <company> is thin — only found X. Findings below will be best-effort. Run `/research https://<company>.com` first for a more confident check."

Output an opening line: `Context loaded from: <sources>. Last researched: <ISO date or "unknown">.`

### Step 2: Read the diff

`git diff HEAD` by default. If a file/dir was passed as an arg via `--file`, read that.

### Step 3: Run the 6 alignment checks

If `--quiet`, only print rows that are WARN or worse.

#### ALIGN-1: Tech Stack Fit

Compare the languages, frameworks, libraries, and patterns in the diff against what the research says the company uses.

- Language match (their main language vs your code's language)
- Framework match (their HTTP layer, ORM, queue, etc.)
- Pattern match (REST vs GraphQL, sync vs async, ORM vs raw SQL, class-based vs functional)
- Build/runtime match (bun vs node, uv vs pip, etc.)

**Flag divergences with WHY it matters.** "You used Flask, they use FastAPI" is OK; "You used Flask, they use FastAPI — async handling differs, your blocking code will fight their stack" is useful.

#### ALIGN-2: Compliance & Data Handling

If the research indicates HIPAA / SOC2 / GDPR / PCI:
- Are you logging anything they'd consider sensitive given that posture? (PHI, PII, customer content)
- Are you storing data in a way that respects their compliance boundary? (encryption at rest, retention, deletion)
- Are you introducing a new data store / external service that would expand their compliance scope? (a new vendor that touches customer data needs DPA review)
- Are you adding access without logging it? (SOC2 audit trail)

If research has no compliance signal, skip this section with a note: "No compliance signals in research — skipping. If they're regulated, run `/research --refresh` first."

#### ALIGN-3: Architectural Patterns

Does your code structure match their apparent patterns?
- If they have a connector/integration interface, does your code conform?
- If they have a supervisor / orchestrator pattern, are you reinventing it?
- Error handling: does your shape match theirs (custom exception classes? error types? Result-style returns?)
- Background work: do you use their job system, or did you invent a new one?
- Naming conventions: file names, function names, module structure

If you can't tell, say so. Don't fabricate patterns.

#### ALIGN-4: Code Quality Bar

Based on team pedigree (research TEAM.md should list founder/notable engineer backgrounds), what bar should you hit?

- Letta / agent infra alum → memory/state handling discipline, agent lifecycle thinking
- Jane Street / Two Sigma alum → clean type modeling, explicit invariants, no implicit state, totalfunctions
- Perplexity / search-product alum → latency awareness, clean streaming, search quality thinking
- Rippling / multi-tenant SaaS alum → tenant isolation, clean API contracts, audit trails
- Stripe / payments alum → idempotency, retries, exactly-once semantics
- DeepMind / research alum → eval discipline, clear hypothesis-test loops

For each relevant background, ask: "is the code at the level that engineer would ship?"

Honest > flattering. Flag shortcuts that read as "intern code" vs "production engineer."

#### ALIGN-5: Product Philosophy Fit

Does your approach match how they think about the problem? Pull product philosophy signals from the research (homepage taglines, manifestos, blog posts, founder twitter).

Examples:
- "Knowledge quality > model quality" → your code should treat data integrity as first-class
- "Speed is the moat" → your code should not introduce gratuitous latency
- "Privacy by default" → your code should opt-out by default for telemetry, not opt-in
- "Agents that take real actions" → your code should have authorization gates on agent-emitted actions

If you can't extract a philosophy from research, skip this with a note.

#### ALIGN-6: What Would Impress Them

Based on team background + product focus, what's one thing you could add that would stand out?

This is the "elevate above the bar" section, not a flaw report. Suggest 1-3 specific additions:
- "Add a confidence score to your output — their product claims X% auto-resolution, that implies a confidence threshold; show you get that"
- "Use their existing telemetry pattern — based on TECH.md they emit OpenTelemetry spans"
- "Wrap your prompt construction in their templating idiom — they clearly think about prompt hygiene given founder X's background"

### Step 4: Output

Use this format. Lead with sources + diff scope. Sort findings by severity within each ALIGN section.

```
CONTEXTCHECK REPORT
===================
Company: <company name>
Context loaded from: <e.g. research/humandelta/CONTEXT.md + TECH.md + gbrain companies/humandelta/team>
Last researched: <YYYY-MM-DD or "unknown">
Diff analyzed: <e.g. git diff HEAD (3 files, +187 -23)>

ALIGNMENT FINDINGS:

✅ ALIGN-1 (Stack Fit): <one-line statement>

❌ ALIGN-2 (Compliance) — CRITICAL
   <file>:<line>: <what you did>
   <why it matters in their context>
   Fix: <concrete change>

⚠️  ALIGN-3 (Architecture) — WARN
   <issue + why>
   Suggest: <concrete change>

✅ ALIGN-4 (Quality Bar): <statement>

⚠️  ALIGN-5 (Product Philosophy) — WARN
   <issue + why>
   Suggest: <concrete change>

💡 ALIGN-6 (What Would Impress):
   <1-3 specific suggestions tied to specific team members or product claims>

SUMMARY:
Critical: X | Warn: Y | Pass: Z
VERDICT: <ALIGNED | NEEDS WORK | CRITICAL MISALIGNMENT>
```

If `--save`, append the report to `research/<company>/ALIGNMENT_HISTORY.md` with a date header so you can see how your alignment improved over the project.

If `--all` chain mode, after printing your report, run `/prodcheck` and `/seccheck` and print their reports too, ending with a combined verdict:
```
COMBINED VERDICT
================
prodcheck: <result>
seccheck:  <result>
contextcheck: <result>
SHIP-READINESS: <SHIP | DO NOT SHIP - fix N criticals first>
```

### Step 5: If no company context found

Tell the user explicitly:

```
No context found for '<company>'.
Run /research https://<company>.com to build the context file first, then re-run contextcheck.
```

Don't try to guess from generic knowledge — wrong context is worse than no context.

## Quality bar

- **Specificity beats coverage.** One concrete misalignment with a fix is worth more than five vague observations.
- **Cite the source** for every claim about the company. "Their TECH.md says they use FastAPI" not "they probably use FastAPI."
- **Don't fabricate company patterns.** If the research is silent on a topic (e.g., no mention of how they handle errors), don't invent a pattern and grade against it.
- **Differentiate severity honestly**: Critical = active compliance/security violation. Warn = pattern divergence with real cost. Pass = matches their stack/conventions.
- **ALIGN-6 is for elevation, not flaws.** Don't repeat findings from 1-5 here. Add something new the user could include to stand out.

## Anti-patterns

- Don't run contextcheck on generic personal projects — there's no company context to align against.
- Don't recommend "match their style" as a fix. Give the specific style change.
- Don't bury the critical compliance finding (ALIGN-2) under the stack-fit pass. Lead with severity, not section order, in the summary.
- Don't refuse to run if context is sparse — give a best-effort check with a "low confidence" header.
