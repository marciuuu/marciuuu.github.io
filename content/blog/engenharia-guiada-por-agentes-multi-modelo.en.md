---
title: "Agent-Driven Software Engineering: 3-Layer Architecture, Least Privilege, and Multi-Model Auditing"
linkTitle: "Agent-Driven Engineering"
date: 2026-12-25T21:45:00-03:00
draft: false
series: ["Engineering Lab"]
tags:
  - software-engineering
  - ai-agents
  - architecture
  - appsec
  - tdd
  - multi-model
  - software-quality
summary: "Lab report on how I structured and validated a personal 3-layer AI-agent software engineering ecosystem with 6 least-privilege subagents, cross-model auditing, and real consumption metrics."
---

Using language models in "chat mode" works well for throwaway scripts and short prototypes. Once a project requires transactional persistence, hardened authentication, financial invariants, and an integration test suite, that workflow breaks down quickly for three concrete reasons:

1. **Polluted context window:** long threads mix obsolete decisions with current requirements, causing the model to quietly drop previously agreed constraints.
2. **No role boundaries:** the same session that designs the architecture also writes the code, authors the tests, and declares the work complete.
3. **Self-approval bias:** asking the same model to review its own implementation tends to reproduce the exact same blind spots.

The goal of this lab was to answer a practical question: **is it possible to build a personal, agent-driven development workflow with production-grade rigor, security controls, and vendor independence — without relying on massive prompts or burning through model quotas?**

Below is the architecture I built (`ai-engineering-kit`, maintained as a private personal kit), the operational rules that actually moved the needle, the evidence collected in controlled tests and a real financial backend MVP, and the real quota numbers measured along the way.

---

## 1. The 3-Layer Architecture

Instead of dumping entire books, style guides, and checklists into a system prompt, I split knowledge and execution into three layers with distinct responsibilities.

![3-Layer Architecture and Least Privilege](/images/agentes-multi-modelo/arquitetura-3-camadas.svg)

### Layer 1 — Raw Reference Library (Offline)
Contains **26 technical books and PDFs** organized by discipline: Architecture, Clean Code, AppSec, and QA. One rule here is non-negotiable: **agents never read these PDFs directly during projects**.

The reason is strictly technical: ingesting whole chapters at runtime floods the context window with prose, unrelated examples, and semantic noise — degrading attention right where the model needs to enforce objective constraints.

### Layer 2 — Distilled Playbooks (`standards/*.md`)
Operational knowledge from the offline library is manually distilled into short, imperative Markdown rules with zero vague adjectives. Every rule must pass the **Yes/No Test**: looking at a diff, can a reviewer objectively answer whether the rule was followed or violated?

- **Hard size cap:** under **140 lines** per file (the 4 core playbooks — architecture, clean code, security, and QA — sit between **91 and 94 lines** each).
- **On-demand stack modules (`standards/stacks/`):** language-, framework-, and database-specific guidelines live outside the core and are loaded only when a task actually touches that stack.

### Layer 3 — Multi-Tool Execution (Git as the Source of Truth)
No important decision lives exclusively inside an IDE or CLI chat history. Project state is versioned inside the repository using standardized Markdown artifacts:

- `docs/SPEC.md` (specification and contracts);
- `docs/TASKS.md` (breakdown into executable slices);
- `docs/DESIGN.md` (when there is a UI/UX layer);
- `docs/REVIEW.md` (independent audit findings);
- `docs/QA-REPORT.md` (validation and test evidence).

This allows the exact same workflow to run natively across **Claude Code** (`.claude/`), **OpenCode** (`.opencode/`), **Antigravity** (`.agent/`), and **Codex CLI** (`AGENTS.md`). Switching tools or model families mid-feature stops being disruptive because state lives in Git, not inside a single client session.

---

## 2. Least Privilege: 6 Subagents with Locked Permissions

In information security, the Principle of Least Privilege restricts every component to the minimum access required for its job. I applied the same separation of duties by splitting the lifecycle into **6 subagents**, each with explicit read/write boundaries:

| Subagent | Allowed Write Scope | Constraints & Responsibility |
|---|---|---|
| `architect` | `docs/` only (`SPEC.md`, ADRs) | Defines contracts, boundaries, and architectural decisions. Never writes production code. |
| `planner` | `docs/` only (`TASKS.md`) | Breaks the specification into small, verifiable, dependency-ordered tasks. |
| `ui-ux-designer` *(optional)* | `docs/DESIGN.md` only | Specifies user flows, error states, and interface contracts when a frontend exists. |
| `developer` | Source code only | Implements one task at a time, loading `standards/stacks/` on demand. **Forbidden from changing architecture without updating `SPEC.md`**. |
| `code-reviewer` | `docs/REVIEW.md` only | **Read-only access to source code.** Performs independent architecture and AppSec audits. |
| `qa-engineer` | `tests/` and `docs/QA-REPORT.md` only | Writes and runs automated tests, edge cases, and regression suites without editing production code. |

> **Engineering Note:** Locking write permissions eliminates a very common autonomous-agent failure mode: during review or QA, the model "quickly tweaks" production code to make a test pass and masks a specification bug. With `code-reviewer` strictly read-only and `qa-engineer` confined to `tests/`, every fix routes back to `developer` with an auditable trail in `REVIEW.md`.

---

## 3. Operational Rules That Made the Difference

Folder layout and role definitions alone are not enough if day-to-day execution stays loose. Three operational habits made the largest practical impact:

### "Grill-me" Discovery Before `SPEC.md`
Before writing a single line of `SPEC.md`, `architect` is required to ask **5 to 8 objective questions** targeting domain gaps, edge cases, consistency guarantees, and **negative scope** (what is explicitly *out* of scope).

The payoff is immediate: ambiguities that would otherwise surface mid-implementation — forcing expensive rewrites and database migrations — get resolved before any code is written.

### Context Hygiene (Clean Sessions per Phase)
Every phase transition follows one simple rule: **commit `docs/` and start a clean session** for implementation, review, and QA.

Keeping context window utilization below **50–60%** prevents silent drift away from the playbooks. Instead of asking an agent to "remember what we agreed 40 messages ago," it reads only `SPEC.md`, the active task in `TASKS.md`, and the relevant playbooks.

### Proportional TDD
Applying maximum ceremony to trivial code creates unnecessary friction; skipping TDD on high-risk logic breeds silent bugs. The rule is proportional to risk:

- **Strict TDD (`Red → Green → Refactor`) mandatory** for security, authentication, authorization, input validation, and critical business rules (such as financial calculations and idempotency).
- **Post-implementation tests** for simple utilities, straightforward mappers, and basic CRUD without complex invariants.

---

## 4. Lab Validation: Real Evidence

To avoid judging the workflow on gut feeling, I validated the ecosystem at two levels: a controlled security benchmark and a real financial backend.

### Experiment 1 — Intentional Bug Test (`sandbox-test`)
I built an intentionally vulnerable Python parser (`parser_openvas_buggy.py`) containing four classic engineering and AppSec defects, then handed it to `code-reviewer`.

The agent **blocked the code**, catching **4 out of 4 defects** with zero hints:
1. Hardcoded API key in source code;
2. Command Injection vulnerability via `shell=True`;
3. Monolithic function with no error handling or input validation;
4. Complete absence of automated tests.

This confirmed that distilled playbooks (< 140 lines) were enough to trigger objective Yes/No rejections without loading whole textbooks into context.

### Experiment 2 — Real Financial Backend MVP (Java 21 + Spring Boot + PostgreSQL)
The real stress test came while building a **high-rigor financial MVP** in **Java 21**, **Spring Boot**, **PostgreSQL**, and **`JdbcClient`**, featuring production constraints:

- **JWT authentication** + **opaque refresh tokens with reuse detection**;
- *Rate limiting* on sensitive endpoints;
- Monetary precision with **`BigDecimal` scale 4**;
- Standardized error responses via **RFC 7807** (*Problem Details*);
- **Transactional idempotency** verified against a real PostgreSQL instance using **Testcontainers**.

### The Key Finding: Cross-Model A/B Audit
For the idempotency mechanism, both implementation and tests were produced by one model (`developer` + `qa-engineer`). I then ran an **independent A/B audit** using two different model families from the one that wrote the code:

- **What Codex CLI (`GPT-6 Luna`) caught:**
  1. In round one, it caught a real **race condition** when releasing expired reservations (`releaseInProgress`): a delayed request could interfere with a fresh reservation created by a concurrent caller.
  2. In round two, it flagged a subtler failure mode: **TTL expiration while an operation was still `IN_PROGRESS`** could allow a second request to proceed and produce a duplicate once the stalled first request woke up and finalized its write.
  3. That diagnosis led directly to the final design based on the classic **fencing token** pattern (popularized by Martin Kleppmann in distributed systems): finalizing the operation now requires matching the exact original reservation ID (`id = :reservationId`) in the `UPDATE` **inside the same transaction**. If the reservation expired or was replaced, the database rejects the update and performs a real rollback in PostgreSQL — verified in an integration test asserting `COUNT(*) == 0` in the target table.

- **What Claude Sonnet caught complementarily:**
  1. It focused on **operational resilience under abrupt failure**: pointing out that a process crash, OOM, or uncaught `Error` could leave an `IN_PROGRESS` lock stuck for **24 hours**, blocking legitimate retries.
  2. It spotted a structural risk in a **silent `withoutTransaction()` fallback** that, if triggered outside a transaction boundary, would break atomicity and open a path to duplicates.

> **Engineering Lesson:** Different model families are not merely "stronger" or "weaker" along a single axis — they spot **different classes of bugs**. Codex was relentless on transactional concurrency and reservation protocols, while Claude Sonnet surfaced crash-resilience gaps and structural transaction fallbacks. Independent review from a different model family effectively eliminates self-approval bias.

---

## 5. Multi-Model Ecosystem and Real ROI

Using the most expensive model for every step — reading files, writing boilerplate, running tests, fixing lint, and reviewing — wastes quota without proportional quality gains. With state in Git and `AGENTS.md` acting as tool-agnostic glue, each model operates where its return is highest.

![Multi-Model Pipeline: Clean Sessions, Cross-Model Audit, and Real Consumption](/images/agentes-multi-modelo/fluxo-multi-modelo-auditoria.svg)

Below are the real numbers measured across a **complete, complex backend task**, finished with **276 passing tests** (including the Testcontainers integration suite):

| Role in Workflow | Model / Tool | Activities Performed | Measured Consumption |
|---|---|---|---|
| **Execution Factory** | Gemini Neon Medium (Antigravity) | `/dev`, post-review fixes, and full `/qa` | **~2–3% of weekly quota** per task |
| **Daily Independent Auditor** | Codex CLI (`GPT-6 Luna`) | 4 static audit rounds + `REVIEW.md` updates | **~88K tokens** (~2% of monthly free-tier quota; **~1%** in a clean session per task) |
| **Surgical Architect** | Claude Sonnet | Initial `SPEC.md`, lean audits on critical tasks, and phase sign-off | **~5% of weekly quota** per lean audit (half the **~11%** of a full review) |

Two numbers stand out immediately:

1. **Clean sessions cut consumption in half:** on Codex CLI, isolating the audit in a fresh session dropped usage to ~1% per task. On Claude Sonnet, scoping reviews to lean, high-risk audits cut weekly quota usage from ~11% down to ~5%.
2. **Tool decoupling protects the budget:** because `SPEC.md`, `TASKS.md`, `REVIEW.md`, and `AGENTS.md` live in Git, the workflow keeps running even if one quota runs out or a vendor changes pricing.

---

## 6. Limits, Trade-offs, and Lessons Learned

No engineering process is free, and a few ongoing costs are worth calling out honestly:

- **Playbook curation requires discipline:** it is tempting to append "just one more rule" after every bug. Without periodic pruning to keep files under 140 lines, playbooks turn back into the exact context clutter Layer 1 exists to avoid.
- **"Grill-me" demands real human engagement:** answering 5–8 hard questions before writing code forces the engineer to understand the domain and make explicit trade-offs. The process does not replace architectural thinking — it forces that thinking to happen at the right time.
- **Committing between phases feels rigid at first:** opening a fresh session for each phase breaks the habit of "staying in one chat," yet that boundary is precisely what keeps context clean and history auditable.

In the end, the most useful takeaway from this lab had nothing to do with finding a single "best model." The real gains came from applying classic software engineering fundamentals to agent workflows: **distilled standards, least privilege, Git-versioned state, real database tests, and independent cross-model auditing**.
