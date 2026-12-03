# InterviewLabAI

> **This is a showcase repository.** The source code is private. This repo
> contains the product overview and a summary-level design only. See
> [Source code access](#source-code-access).

An adaptive, self-hosted platform for technical interview preparation, built
as a production-grade **LLM application**: tool-using agents, a hybrid RAG
pipeline over a 62k-chunk corpus with a measured retrieval-quality harness,
deterministic scoring on top of LLM-extracted evidence, sandboxed code
execution, cost/latency tracing, and a load-tested WebSocket backend.

> **Design principle:** the LLM produces *evidence*; the code produces the
> *score*. No grade, mastery estimate, or hiring signal shown to the user is
> ever a number the model wrote.

| Document | What it covers |
|---|---|
| **README.md** (this file) | What the product does, highlights, measured results |
| [**docs/HLD.md**](docs/HLD.md) | Summary-level design: goals, system context, capabilities, design principles, known limits |

---

## Screenshots

| | |
|---|---|
| ![Dashboard](screenshots/01-dashboard.png) **Dashboard:** recurring weaknesses, per-domain scores, interview modes | ![Per-answer grading](screenshots/02-mock-answer-grading.png) **Mock interview grading:** expected vs covered vs missing vs errors for every answer |
| ![Design rounds](screenshots/04-design-rounds.png) **Design rounds:** 60-minute single-problem interviews in timed phases | ![Reference design](screenshots/05-reference-design.png) **Reference design:** calibrates grading; rendered architecture diagram |

---

## What it does

### 1. Adaptive DSA tutor
- **32 concepts** in a prerequisite graph, from arrays to segment trees,
  ANN search and consistent hashing.
- **Knowledge tracing:** a probabilistic model of what the learner knows,
  updated after every attempt, drives which problem comes next. No LLM in
  that decision.
- **Real code execution** against sample, hidden and performance tests.
  Grading checks the logic, not the output format.
- **Cognitive diagnosis** of where the reasoning broke down, which picks
  the next teaching action.
- **Credit for working independently:** hints and revealed solutions
  reduce the credit for a solve.

### 2. Mock interviews: 12 modes, 1,000+ curated topics
System Design · RAG / AI Systems · OS / Networking / Distributed · Platform /
DevOps · Cloud Architecture · Database Internals · ML Systems · Mathematics
for ML · Advanced Python · Principal Behavioral · DSA Discussion · CTO
Architecture Pitch

- **Formats:** topic interviews, **full 60-minute design rounds** (28
  problems, each with a reference design that calibrates grading, plus CTO
  pitch scenarios), and section mocks.
- **Interview or guided practice:** timed and strict, or step-by-step with
  thinking templates.
- **Grounded in sources:** questions and follow-ups are retrieved from the
  domain's corpus.
- **Strict per-answer grading:** every answer is checked for what it
  covered, what it missed and any errors, at a senior/principal bar.
- **Resumable:** sessions survive a closed tab or a server restart.

### 3. Progress and readiness
- Per-domain scores that separate *not assessed* from *weak*.
- Recurring weaknesses tracked over time.
- Screening readiness for remote-hiring platforms (timed coding, verified
  Python quiz, written communication).
- Study roadmaps and full past Q&A history.

---

## Engineering highlights

| Area | Highlight |
|---|---|
| **LLM access layer** | One access point with concurrency limiting, retries and per-call tracing |
| **Hybrid RAG** | Local dense + keyword retrieval with re-ranking. Zero per-query API cost. |
| **Measured retrieval** | Evaluation harness; a chunking change raised **hit@5 from 83% to 91%** in an A/B test |
| **Robust ingestion** | Incremental and content-addressed; several real-world PDF extraction defects found and fixed |
| **Deterministic scoring** | All scores computed in code from structured LLM evidence |
| **Multi-agent generation** | Offline planner / executor / verifier pipelines; the live interviewer stays a single persona |
| **Verified content** | Generated problems and questions are tested or independently re-checked before use |
| **Sandbox** | Learner code runs with time, memory and output limits |
| **Observability** | Latency, tokens and cost tracked for every LLM call |
| **Load tested** | About 100 concurrent sessions healthy, no errors well beyond that |
| **Infra** | Docker, CI on every push, Terraform for AWS |

---

## Tech stack

**Backend:** Python, FastAPI, Anthropic Claude, ChromaDB, PostgreSQL, Redis, OpenTelemetry
**Frontend:** React, Vite, CodeMirror, Excalidraw, Mermaid
**Ops:** Docker, GitHub Actions, Terraform (AWS), Locust

---

## Status and known limits

- Single-tenant by design (no authentication layer yet).
- The AWS infrastructure is defined but not yet deployed.
- The sandbox isolates at the process level, not a container jail.

---

## Source code access

The implementation (backend, frontend, curriculum data, tests, infra) is
kept in a private repository. A detailed design document, the engineering
log, a code walkthrough, or a live demo are available to prospective
clients and employers on request. Contact me through GitHub.

---

## License

Copyright (c) 2026 Jatin Rout. All rights reserved. See [LICENSE](LICENSE).
