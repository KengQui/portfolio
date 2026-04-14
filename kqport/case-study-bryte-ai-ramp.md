# Case Study: I Didn't Use AI as a Tool — I Designed With It

**Designer:** Keng Qui Chia
**Company:** UKG
**Product:** Bryte AI — conversational HCM assistant used by enterprise employees
**My role:** Lead designer, end-to-end ownership

---

## What makes this case study different

Most designers who say they "use AI in their workflow" mean they paste things into Claude to draft copy faster or summarize a document. That's table stakes.

What I did was different: I used Claude Code to **build a tool** that extended my design leverage across a team — and the tool I built was itself a design problem. I had to design the prompts, the interaction patterns, the guardrails, and the workflow that made it work for non-technical collaborators.

This is the case study where AI wasn't my assistant. It was my medium.

---

## The problem

UKG's Bryte AI runs on seven specialized agents. A user might ask about their schedule, follow up about a paycheck discrepancy, then update their address — all in one conversation. Three agents handled those requests. The user sees one chat window.

The experience was breaking in ways users felt but couldn't name. They'd give information and get asked for it again. Failures went silent. One agent sounded casual, the next sounded like a legal filing. Users described it as "talking to a machine" and "like being transferred between departments."

Engineering was building the invisible orchestrator layer — the system that coordinates all seven agents — without any UX guidance. No shared definition of what "good" meant. Every agent team made their own calls.

**My job:** Define what the experience should be, specifically enough for engineering to build it and test it.

---

## The design challenge inside the design challenge

The spec needed to cover nine areas of orchestrator behavior: intent detection, agent routing, context management, conversation memory, tone consistency, fallback and recovery, guardrails, response formatting, and UX metrics. That's 45+ behavioral rules, each requiring rationale, implementation notes, concrete examples, test scenarios, and cross-references to an evaluation framework.

I couldn't write all of this accurately alone. The real knowledge lived with the people closest to the product — researchers, PMs, support staff — none of whom had engineering backgrounds or knew how to write specs in a consistent technical format.

The problem I had to solve before I could solve the spec problem: **how do I extract specialized knowledge from five non-technical people and turn it into structured, consistent, engineer-ready documentation — without being the bottleneck for every sentence?**

---

## What I built: an AI-powered team workflow

I built a custom Claude Code skill — a domain-specific AI collaborator — and designed it the way I'd design any product: with a specific user, specific tasks, and specific quality criteria in mind.

### What I designed into it

**Domain knowledge.** The skill knew all seven Bryte agent names, their domains, what each section of the spec was responsible for, and how sections connected to each other. A teammate working on the "Agent Routing" section got routing-specific guidance, not generic writing help.

**The rule format as a constraint.** Every behavioral rule in the spec follows the same structure: a MUST/SHOULD/MAY priority level, a rationale tied to a UX principle, implementation notes written for engineers, a concrete example using real agent names and real user language, and a cross-reference to eval criteria. I designed the skill to know this format and enforce it — flagging rules that were too vague to test, missing fields, or using internal system language users would never see.

**Prompts that asked the right design questions.** I wrote the prompts that the skill would surface to teammates:
- *"For each rule in your section, what's the failure mode if this breaks?"*
- *"Which rules in your section add extra turns or latency? Is the UX benefit worth the cost?"*
- *"Rewrite all user-facing messages in your section using plain employee language."*

These weren't generic writing prompts. They were the questions I would have asked in a design review — embedded in the tool so they happened without me in the room.

**Cross-section consistency checks.** Before anyone opened a pull request, the skill could check their section against all other sections for contradictions, undefined references, or terminology inconsistencies. Nine people working in nine files — this would have broken down into a mess without a systematic check.

**Validation infrastructure.** I wrote a validation script that ran structural checks on any section file — missing required fields, incorrect rule ID formats, incomplete test scenario tables — so quality issues surfaced before review, not during.

### What the workflow looked like for teammates

A teammate with no engineering background opened their assigned section file, ran an orientation prompt I designed, and immediately got: a summary of what was there, what looked vague, what was missing based on the eval criteria, and a set of questions to work through. They contributed real domain knowledge — things only they knew about how Bryte actually behaves — and the tool shaped it into the right format.

They didn't need to understand git, markdown formatting conventions, or how to write a testable behavioral requirement. I'd designed that knowledge into the system.

---

## Why this is a design story, not a productivity story

The easy framing is: "I used AI and shipped faster." That's not the point.

The point is that I looked at a knowledge-transfer problem and designed a system to solve it. The system happened to be built with Claude Code. I could have tried to solve it with a style guide and weekly check-ins — that would have been slower, more inconsistent, and wouldn't have scaled past me.

Instead I asked: what does my teammate need to do their best work on this? What questions should they be answering that they don't know to ask? What quality bar should the output meet, and how do I make that bar automatic instead of manual?

Those are design questions. Claude Code was how I built the answer.

---

## The rest of the work

### Measurement before specification

Before writing a single rule, I built the evaluation framework — 8 UX principles with testable criteria, connected to a per-release scorecard. If I couldn't measure an experience outcome, I had no business specifying it. The measurement system also gave every rule a "why it matters" that I could defend in prioritization conversations with PM and Engineering.

### Rules written from the user's perspective

Every requirement describes what a user experiences — not how engineering should build it.

Not: *"Use a shared session state layer for context persistence."*

Instead: *"When routed from one agent to another, the second agent must not ask for information the user already provided. The user must never experience a 'starting over' moment within a single conversation."*

Engineering owns the how. I own the what and the why.

### Failure states as first-class design work

I wrote explicit behavioral rules for: ambiguous intent, out-of-scope agent requests, API failures, conversation loops, repeated misroutes, frustrated users, system-wide outages. Failure paths are where trust is won or lost. They deserved as much attention as the happy path.

---

## What shipped

- **Behavioral spec** — 9 sections, 45+ testable rules, covering the full orchestrator surface
- **Evaluation framework** — 8 UX principles, testable criteria, release scorecard structure
- **Custom Claude Code skill** — domain-aware AI collaborator with embedded quality checks, design review questions, and consistency validation
- **Validation script** — automated structural checks before any section goes to review
- **Team workflow and onboarding** — kickoff guide and presentation that brought five teammates into the process and had them contributing in their first session

---

## What I can bring to Ramp

Ramp is building AI into high-stakes B2B workflows where users have real expectations and no patience for systems that make them repeat themselves or fail without explanation. I've worked on that exact problem.

But the more relevant thing is this: Ramp wants designers who use AI tools as a core part of how they work. I don't just use them — I design with them. I've built AI workflows that extend team leverage, embedded quality criteria into AI tooling so it runs without me, and used Claude Code the way a product team uses infrastructure: something you design thoughtfully, maintain over time, and build other work on top of.

That's not a skill I'm developing. It's how I already operate.

---

*Work samples and documentation available on request. Bryte AI materials are internal UKG tools.*
Here's the distinction: Ramp's job description says they want designers who use Claude Code and LLMs. What they're imagining is someone who uses Claude to draft a spec or uses Cursor to   
  prototype a component faster. That's the baseline they're trying to filter for.  
                                                                                                                                                                                              
  What you actually did is a level above that:                                     

  - You didn't use Claude Code as a tool. You built a tool with Claude Code — a custom skill with domain knowledge, quality checks, and a team workflow baked in.
  - You used it to extend your leverage — five non-technical people contributing to a structured, consistent document system without needing to understand the underlying conventions.
  - You designed the prompts, the guardrails, the interaction patterns. That's closer to AI product design than AI-assisted design.

  Most candidates applying to that Ramp role who say "I use Claude" mean they paste things into claude.ai. You built an AI-powered team workflow. That's a real differentiator.

  Where I'd push back on myself from the case study: I framed the Claude Code section as a productivity story ("shipped faster"). It should be framed as a design story — you recognized that
  your team's knowledge was the bottleneck, designed a system to extract and standardize it, and used Claude Code as the mechanism. That's product thinking applied to your own process. Ramp
  specifically says they want designers who "share learnings and contribute to design patterns across the organization." You literally built infrastructure to do exactly that.

  The honest limit of this argument: It's a strong differentiator for the AI fluency part of the job. It doesn't answer the Figma portfolio question, which is a separate requirement they'll
  still look for. But on the AI tools dimension — you're not at their level, you're ahead of it.

