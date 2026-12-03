# High-Level Design — InterviewLabAI

| | |
|---|---|
| **Status** | Overview of the as-built system |
| **Companion docs** | [README](../README.md) · Detailed design, low-level design and engineering log available on request |

This is a summary-level design. Implementation details (module layout,
scoring formulas, prompts, retrieval parameters, data schemas) are
intentionally left out of the public version.

---

## 1. Problem

Most interview-prep products are static content or LLM chat wrappers.
Neither measures whether the learner could pass a real interview.

**Goals**
1. **Adapt to the learner:** choose what to practise next from a model of
   what they know, not a fixed sequence.
2. **Grade like an interviewer, reproducibly:** real code execution for
   coding; strict rubric grading for open-ended answers.
3. **Ground the content:** questions and follow-ups come from a curated
   corpus of books and papers, not the model's memory.
4. **Report readiness honestly:** separate "not assessed" from "weak",
   discount assisted work, and let old evidence fade.

**Non-goals:** multi-tenant SaaS, a human-interviewer marketplace, running
untrusted code from anonymous users.

---

## 2. System context

```mermaid
flowchart LR
  user([Learner]) --> spa[Web app]
  spa -- REST + WebSocket --> api[Backend API]
  api --> llm[(LLM provider)]
  api --> stores[(Relational DB · Key-value store · Vector index)]
  admin([Operator]) -- documents --> api
```

The only external dependency is the LLM provider. Retrieval (embeddings,
keyword search, re-ranking) runs locally, so it has no per-query cost and
corpus text never leaves the machine.

---

## 3. Capabilities

| Capability | What it does |
|---|---|
| **Adaptive DSA tutor** | Picks the next concept and problem from the learner's knowledge model, tutors with graded hints, runs submitted code against tests, and diagnoses where reasoning broke down. |
| **Mock interviews** | 12 interview domains in several formats: topic interviews, full timed design rounds, section mocks and guided practice. Every answer is graded individually against a strict rubric. |
| **Knowledge retrieval (RAG)** | Incremental ingestion of PDF, DOCX and Markdown into a per-domain index, with hybrid retrieval to ground the interviewer. |
| **Content generation** | Topic outlines, questions, problems and reference designs are generated once, verified, and cached. |
| **Progress and readiness** | Per-domain scores, recurring weaknesses, screening-readiness checks, study roadmaps and full answer history. |

---

## 4. Design principles

- **The LLM produces evidence; code produces the score.** Grades, mastery
  estimates and hire signals are computed deterministically, so they are
  reproducible and can be replayed after rubric changes.
- **Conversation and scoring are separated.** The interviewer and tutor
  only produce a transcript. A separate layer grades it and updates state,
  so the persona never sees or changes the learner's score.
- **Generated content must prove itself** before learners see it (tests,
  execution, independent re-checks).
- **Nothing is lost.** Sessions are saved after every turn and resume after
  a closed tab or restart.
- **Cost is cut only where quality is unchanged:** caching and removing
  duplicate calls, never weaker models on learner-facing paths.

---

## 5. Data

| Store | Role |
|---|---|
| Relational database | Durable learner knowledge model and attempt history |
| Key-value store | Live session state, learner profile, caches, telemetry |
| Vector index | Embedded corpus for retrieval |
| Versioned content files | Curriculum, outlines, question banks, reference designs |

Scale: about 62k corpus chunks across 11 domains and about 1,000 curated
interview topics.

---

## 6. Quality, operations and security

- **Measured retrieval quality** with an evaluation harness; a chunking
  change was adopted only after an A/B test showed a gain (hit@5 83% → 91%).
- **Observability:** every LLM call is traced for latency, tokens and cost.
- **Load tested:** about 100 concurrent sessions healthy, degrading
  gracefully (no errors) well beyond that.
- **Sandboxed code execution** with time, memory and output limits; hidden
  test cases never reach the client.
- **Delivery:** containerised, CI on every push, infrastructure-as-code for
  AWS.

---

## 7. Known limits

| Limit | Next step |
|---|---|
| Single-user, no authentication | Identity provider at the edge, per-user isolation and rate limits |
| Process-level sandbox | Container or micro-VM runner before any shared deployment |
| Single-node vector index | Managed vector store for high availability |
| Cloud infrastructure defined but not yet deployed | Apply, add CD and HTTPS |
