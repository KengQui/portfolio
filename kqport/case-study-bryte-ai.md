# Case Study: Defining the UX Standard for a Multi-Agent AI System

**Role:** Sr. UX Designer, AI Systems
**Company:** UKG
**Product:** Bryte AI — HCM conversational assistant
**Scope:** Orchestrator behavioral specification + UX evaluation framework
**My role:** Solo IC; led cross-functional alignment across UX, Engineering, and PM

---

## The problem

UKG's Bryte AI is a multi-agent system — seven specialized AI agents (scheduling, timesheets, payroll, HR tasks, and more) coordinating behind a single chat interface. Users experience one conversation. Behind the scenes, requests are routed, context is passed, and control shifts between agents constantly.

Engineering was building this system without a behavioral specification. There were no written rules for how the orchestrator — the invisible layer that manages all the agents — should behave from a UX perspective. No rules for what happens when intent is ambiguous. No rules for context passing between agents. No rules for failure states, tone consistency, or sensitive topic handling.

The result: each agent team made their own decisions. The experience felt fragmented. Users were asked to repeat themselves. Failures were silent. The system felt like a call center, not an assistant.

**The question I needed to answer:** How do you define UX quality for a system nobody sees — one that controls everything but surfaces nothing?

---

## What made this hard

This wasn't a standard UX problem. There were no screens to design. The deliverable had to be:

- **Specific enough** for an engineer to write a test case
- **Grounded in real behavior** — not aspirational vague guidelines
- **Maintainable** — a living document the team could evolve across releases
- **Connected** — tied to an evaluation framework so rules could actually be measured

And I had to build both the spec and the eval framework, then connect them — from scratch, alongside a team that hadn't worked this way before.

---

## My approach

### 1. Built the evaluation framework first

Before writing a single behavioral rule, I built the quality measurement system. If I couldn't measure something, I shouldn't be specifying it.

I defined 8 UX principles — conversation flow, memory, routing accuracy, tone, recovery, empathy, performance, and domain knowledge — with specific, testable eval criteria for each. These became the foundation everything else mapped to.

The structure separated **timeless** quality goals (what good looks like, always) from **time-bound** release targets (what "good enough" looks like this quarter). This let the team track progress without confusing "we're not there yet" with "this isn't the goal."

### 2. Translated eval criteria into behavioral rules

I designed a rule format that forced specificity:

- **MUST / SHOULD / MAY** — priority levels, not vague intent
- **Rationale** — tied explicitly to a UX principle
- **Implementation notes** — what needs to happen, not how to code it
- **Example** — concrete HCM scenario using real agent names and real user language
- **Cross-reference** — which eval criteria this rule satisfies (many-to-many, not 1-to-1)

This format meant every rule was testable and traceable. "Handle errors gracefully" became: *"When an API call fails, the orchestrator MUST acknowledge the error, give a plain-English explanation, and offer a retry or resource link. It MUST NOT display raw error messages, status codes, or system language."*

### 3. Structured the spec around orchestrator responsibilities

I organized the spec into 9 sections, each covering a distinct area of orchestrator behavior:

| Section | What it governs |
|---|---|
| Intent Detection | How the system identifies what the user wants |
| Agent Routing | How requests are matched and handed to the right agent |
| Context Management | What information passes between agents |
| Conversation Memory | What the system remembers within and across sessions |
| Tone Consistency | How the system maintains one voice across 7 agents |
| Fallback & Recovery | What happens when things go wrong |
| Guardrails & Safety | PII handling, sensitive topic detection, compliance |
| Response Formatting | Length, structure, progressive disclosure |
| UX Metrics | What to log and why |

Each section includes: rules, test scenarios, open questions for engineering, and an eval criteria cross-reference table.

### 4. Built a workflow for the team to take ownership

I couldn't write all 9 sections alone and have them reflect how Bryte actually behaves. The draft content needed domain knowledge from people closer to the product.

I designed a team workflow using Claude Code as a writing assistant — with a custom skill I authored that knew the Bryte agent names, the rule format, the quality standards, and how to cross-check sections against each other. I wrote a kickoff guide that let non-technical teammates contribute spec content through guided prompts, without knowing git or engineering conventions.

This turned a document I was writing into a system the team maintains.

---

## Key design decisions

**Eval criteria as navigation, not hierarchy.** The relationship between eval criteria and spec rules is many-to-many. One rule can satisfy multiple criteria; one criterion can be addressed by multiple rules. I built cross-reference tables (not inline 1-to-1 tags) to reflect this honestly — and to let team members navigate from eval criteria they already knew to the rules that covered them.

**Rules describe experience, not implementation.** Every rule is written from the user's perspective. *"The second agent must not re-ask for information the user already provided"* — not *"use a shared Redis cache for session state."* Engineering decides the how. I specify the what.

**Failure states got equal weight to happy paths.** The spec includes rules for ambiguous intent, out-of-scope requests, API failures, conversation loops, system-wide outages, repeated misroutes, and frustrated users. These failure paths are where trust is actually won or lost.

**MUST vs SHOULD is a deliberate UX prioritization.** Not everything can be P0. I used MUST for behaviors that, if missing, produce broken or harmful experiences. SHOULD for behaviors that raise quality but have justified exceptions. This gave engineering a clear priority order without making every rule feel equally urgent.

---

## What I made

- **Evaluation framework** — 8 UX principles with testable criteria, a releases structure for tracking per-release targets and scores, and a scorecard format for ongoing eval cycles
- **Orchestrator behavioral spec** — 9 sections, 45+ rules, test scenarios for each rule, open questions surfaced for PM and Engineering
- **Eval criteria cross-reference tables** — across all 9 sections, connecting the spec to the measurement system
- **Custom Claude Code skill** — an AI writing assistant tuned for this project, with domain knowledge, quality checks, and workflow guidance baked in
- **Kickoff guide and presentation materials** — onboarded a distributed team to contribute spec content using the established format

---

## Impact

- Engineering now has a written behavioral contract for the orchestrator — a source of truth for what to build and what to test
- The eval framework connects spec rules to scorecard rows, closing the loop between what's specified and what's measured
- The spec format and team workflow are reusable — the same approach can be applied to individual agent specs as those are developed
- Team members without engineering backgrounds can contribute to and maintain behavioral spec content

---

## What this showed me about AI UX

Designing AI systems isn't about designing screens. It's about designing the logic of experience — the rules that govern how a system behaves across thousands of different user paths, most of which you'll never see directly.

The most important design artifact in a multi-agent system isn't a flow diagram. It's the spec that tells engineering exactly what "good" means — and exactly what it doesn't.

---

*Portfolio note: Document references and work samples available on request. The spec and eval framework are internal UKG tools.*
