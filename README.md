# Handy Subagents

> A production-oriented open-source library of autonomous AI subagents with human-in-the-loop workflows, built for [OpenCode](https://opencode.ai) — for software engineering, automation, and complex workflow orchestration.

![Status](https://img.shields.io/badge/status-active--development-blue)
![Subagents](https://img.shields.io/badge/subagents-1%20in%20development-orange)
![Human In The Loop](https://img.shields.io/badge/Human--in--the--Loop-supported-green)
![Built For](https://img.shields.io/badge/built%20for-OpenCode-purple)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Table of Contents

- [Handy Subagents](#handy-subagents)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Why Handy Subagents](#why-handy-subagents)
  - [Core Philosophy](#core-philosophy)
    - [AI Should Not Guess](#ai-should-not-guess)
  - [Human-In-The-Loop Workflow](#human-in-the-loop-workflow)
  - [Reliability Architecture](#reliability-architecture)
    - [Persistent State](#persistent-state)
    - [Checkpoint Recovery](#checkpoint-recovery)
    - [Reusable Decisions](#reusable-decisions)
  - [Repository Structure](#repository-structure)
  - [Standard Subagent Structure](#standard-subagent-structure)
  - [Available Subagents](#available-subagents)
  - [Prerequisites](#prerequisites)
  - [Installation \& Quickstart](#installation--quickstart)
  - [Usage Example](#usage-example)
  - [Who Is This For](#who-is-this-for)
  - [Roadmap](#roadmap)
    - [Agent Ecosystem](#agent-ecosystem)
    - [Agent Infrastructure](#agent-infrastructure)
    - [Developer Experience](#developer-experience)
  - [Contributing](#contributing)
  - [Security](#security)
  - [License](#license)
  - [Vision](#vision)

---

## Overview

Handy Subagents is an open-source library of reusable **OpenCode subagents** designed to solve complex, real-world workflows with reliability, transparency, and human control.

The goal of this project is not to create a collection of clever prompts.

The goal is to build **reliable AI workflow systems** that can:

- understand complex requirements
- maintain context across multiple sessions
- ask for clarification when information is missing
- preserve decisions instead of re-deciding them
- recover from interruptions and failures
- produce structured, machine-readable outputs
- support real collaboration between humans and AI

Handy Subagents treats AI agents as **software systems**, not temporary conversations — every subagent has an explicit scope, a defined state machine, documented inputs/outputs, and a human-approval protocol.

---

## Why Handy Subagents

Most AI workflows fail in practice because agents:

- lose context between sessions
- make hidden assumptions instead of asking
- forget previous decisions and re-litigate them
- cannot recover cleanly after an interruption
- generate inconsistent, non-reusable output
- lack any validation mechanism
- are hard to reuse across projects or teams

Handy Subagents addresses this by bringing standard engineering practices into agent design:

- persistent, on-disk state management
- checkpoint-based, resumable execution
- explicit human-in-the-loop decision points
- reusable knowledge storage (decisions become project memory)
- structured output contracts (JSON Schemas)
- validation steps
- documented workflows for every subagent

---

## Core Philosophy

### AI Should Not Guess

When a subagent encounters a genuinely ambiguous or high-impact decision, it must not silently pick an answer.

Instead, it should:

1. identify the missing information
2. create a **question** artifact
3. stop and wait for human input
4. once answered, normalize the answer into a **decision**
5. continue, referencing the approved decision from then on

Example question artifact:

```json
{
  "question_id": "Q-001",
  "phase": 3,
  "question": "Which authentication strategy should the application use?",
  "reason": "Multiple valid technical approaches exist and the choice affects the data model.",
  "options": ["OAuth 2.0", "Magic link", "Username/password + sessions"],
  "blocking": true,
  "status": "waiting_for_answer"
}
```

**Handling unanswered questions:** `blocking: true` questions have no automatic timeout — the subagent will not proceed past them, by design. Non-blocking questions (naming conventions, minor defaults, etc.) may be given a reasonable default so work isn't stalled, but the default is always logged as an explicit assumption in the relevant output file, never silently applied.

---

## Human-In-The-Loop Workflow

```
                 Input
                   │
                   ▼
               Analysis
                   │
                   ▼
           Decision Detection ───── no ambiguous decision ─────┐
                   │                                           │
                   │ ambiguous / high-impact decision found    │
                   ▼                                           │
          Write question.json                                  │
                   │                                           │
                   ▼                                           │
        ⏸  PAUSE — wait for human                              │
                   │                                           │
        human writes answer.json (may be a new session)        │
                   │                                           │
                   ▼                                           │
          Normalize into decision.json                         │
                   │                                           │
                   └───────────────────────────────────────────┤
                                                                 ▼
                                                            Execution
                                                                 │
                                                                 ▼
                                                            Validation
                                                                 │
                                                                 ▼
                                                        Structured Output
                                                                 │
                                                                 ▼
                                                           State Update
                                                                 │
                                                    (loop back into Analysis
                                                     for the next phase)
```

This keeps AI doing the heavy lifting on repetitive analysis and drafting, while humans stay responsible for decisions that actually matter — and the pause is a real pause: a subagent can stop mid-workflow, and a human can resume it hours or days later without losing anything.

---

## Reliability Architecture

### Persistent State

Every subagent that runs against a project maintains its own state **inside that project**, namespaced by subagent name so multiple Handy Subagents can be used side-by-side without colliding:

```
your-project/
└── .handy-subagents/
    └── project-engineering-orchestrator/
        ├── state.json
        ├── checkpoints/
        ├── questions/
        ├── answers/
        ├── decisions/
        └── outputs/
```

Stored information includes:

- current phase
- completed steps
- pending questions
- generated artifacts
- execution history

### Checkpoint Recovery

Long-running AI workflows can be interrupted by API limits, network issues, closed terminals, or context limits. Handy Subagents checkpoint after every completed phase so work resumes from the last successful step instead of restarting from scratch.

Example:

```
Phase 3 — Technical Planning

Completed:
✓ Requirements analysis
✓ Architecture review

Resume:
→ Implementation planning
```

### Reusable Decisions

Human input becomes reusable project knowledge, but it's tracked in two distinct forms:

- **`answers/`** — the raw, unmodified human response to a specific question, tied to a `question_id`.
- **`decisions/`** — a normalized, reusable statement derived from one or more answers, including rationale, so future phases can reference *"the decision"* rather than re-reading raw conversation history.

Example:

`answers/Q-001.json`

```json
{
  "question_id": "Q-001",
  "answer": "Let's go with OAuth 2.0",
  "answered_by": "project_owner",
  "answered_at": "2024-01-15T10:30:00Z"
}
```

`decisions/D-001.json`

```json
{
  "decision_id": "D-001",
  "source_question_id": "Q-001",
  "topic": "authentication_strategy",
  "decision": "Use OAuth 2.0 for application authentication.",
  "rationale": "Chosen for third-party login support and reduced credential-storage liability.",
  "approved_by": "project_owner",
  "status": "approved"
}
```

Future phases and future sessions reuse `decisions/`, not raw answers — this is what prevents a subagent from re-asking the same question after a restart.

---

## Repository Structure

```
handy-subagents/
├── README.md                     # you are here
├── LICENSE
├── CONTRIBUTING.md
├── shared/
│   └── schemas/                  # shared contracts used by every subagent
│       ├── question.schema.json
│       ├── answer.schema.json
│       ├── decision.schema.json
│       └── state.schema.json
└── subagents/
    └── project-engineering-orchestrator/
        ├── README.md              # full docs for this specific subagent
        ├── manifest.json          # repo-level metadata (not read by OpenCode)
        ├── agent.md                # the actual OpenCode agent definition
        ├── workflows/
        │   └── phases.md
        ├── schemas/                # output contracts specific to this subagent
        ├── examples/
        │   └── habit-tracker/      # full worked example, inputs → outputs
        └── scripts/
            └── validate_outputs.py
```

---

## Standard Subagent Structure

Every subagent in this repo follows the same layout so they're predictable to install, read, and contribute to:

| File/Folder | Purpose |
| --- | --- |
| `README.md` | Human-facing docs: purpose, inputs, outputs, how to install and invoke it |
| `manifest.json` | Repo-only metadata — name, slug, category, status, **version**, tags. Used for indexing this repo, not consumed by OpenCode |
| `agent.md` | The actual OpenCode agent definition (YAML frontmatter + system prompt) — this is the file OpenCode loads |
| `workflows/` | Detailed phase-by-phase behavior, kept out of `agent.md` to keep the system prompt lean |
| `schemas/` | JSON Schemas for every structured artifact this subagent produces |
| `examples/` | At least one full, real run-through with inputs and generated outputs |
| `scripts/` | Optional validation/utility scripts (e.g. schema validation) |

Example `manifest.json`:

```json
{
  "name": "Project Engineering Orchestrator",
  "slug": "project-engineering-orchestrator",
  "category": "Software Engineering / Product Development",
  "status": "in_development",
  "version": "0.1.0",
  "opencode_compatibility": ">=0.1.0",
  "tags": ["planning", "architecture", "product-management"]
}
```

A subagent's `agent.md` must define, at minimum:

- purpose and explicit non-goals
- required inputs
- produced outputs (and their schemas)
- phase/workflow structure
- validation rules
- failure handling
- human approval points (which decisions are blocking vs non-blocking)

---

## Available Subagents

| Subagent | Status | Category | Description |
|---|---|---|---|
| [Project Engineering Orchestrator](./subagents/project-engineering-orchestrator/README.md) | 🟡 In Development | Software Engineering / Product Development | Turns a product idea into a validated, phased engineering plan — discovery, product plan, architecture, milestones, and execution tasks. |

**Status legend:** 🟢 Stable · 🟡 In Development · 🔴 Planned

See each subagent's own README for full capabilities, inputs/outputs, and usage examples.

---

## Prerequisites

- [OpenCode](https://opencode.ai) installed and configured with at least one model provider (Anthropic, OpenAI, or a compatible provider)
- Git
- (Optional) Python 3.10+ — only needed if you want to run the schema validation scripts included with a subagent

> OpenCode is under active development. Command syntax shown below reflects current conventions — always cross-check against the [official docs](https://opencode.ai/docs) if something doesn't match your installed version.

---

## Installation & Quickstart

**1. Install OpenCode** (if you haven't already):

```bash
curl -fsSL https://opencode.ai/install | bash
```

**2. Clone this repository:**

```bash
git clone https://github.com/<your-username>/handy-subagents.git
cd handy-subagents
```

**3. Install a subagent into a project.**

OpenCode loads custom agents from `.opencode/agent/` in your project (project-scoped) or `~/.config/opencode/agent/` (available in every project). Copy the whole subagent folder so its reference files (`workflows/`, `schemas/`) travel with it:

```bash
# Project-scoped install (recommended for trying it out)
mkdir -p /path/to/your-project/.opencode/agent
cp -r subagents/project-engineering-orchestrator /path/to/your-project/.opencode/agent/

# OR global install (available across all your projects)
mkdir -p ~/.config/opencode/agent
cp -r subagents/project-engineering-orchestrator ~/.config/opencode/agent/
```

**4. Launch OpenCode inside your project:**

```bash
cd /path/to/your-project
opencode
```

**5. Invoke the subagent** by mentioning it (exact invocation syntax may vary by OpenCode version — check `opencode --help` or the docs):

```
@project-engineering-orchestrator I want to build a habit-tracking app for iOS and Android.
```

The subagent will initialize `.handy-subagents/project-engineering-orchestrator/` in your project and begin Phase 0.

---

## Usage Example

```
> @project-engineering-orchestrator I want to build a habit-tracking app.

Project Engineering Orchestrator:
Starting Phase 1 — Discovery. No existing state found; initializing
.handy-subagents/project-engineering-orchestrator/.

I have a few clarifying questions before I can proceed to product planning.

Q-001 [BLOCKING]
Question: Should this be a single cross-platform app (e.g., React Native/Flutter)
or two native apps (iOS + Android)?
Reason: This materially changes the technical plan, team structure, and timeline.
Options: ["Cross-platform", "Native (separate codebases)", "Web-first / PWA"]

→ Waiting for your answer before continuing.
  (Written to .handy-subagents/project-engineering-orchestrator/questions/Q-001.json)
```

A full worked example, from initial prompt to final execution plan, is available in
[`subagents/project-engineering-orchestrator/examples/habit-tracker/`](./subagents/project-engineering-orchestrator/examples/habit-tracker/).

---

## Who Is This For

**Software Engineers** — understand unfamiliar codebases, generate implementation plans, automate repetitive engineering tasks, improve documentation.

**Product Managers** — turn ideas into execution plans, define requirements, surface missing information early, collaborate more effectively with engineering.

**Technical Founders** — plan products, validate technical decisions, produce engineering roadmaps, move faster without skipping the thinking.

**AI Engineers** — use Handy Subagents as a reference implementation for building reliable, resumable, human-in-the-loop agents on top of OpenCode.

---

## Roadmap

### Agent Ecosystem

- Project Engineering Orchestrator
- Code Review Agent
- Architecture Review Agent
- Documentation Agent
- Testing Strategy Agent
- Product Discovery Agent

### Agent Infrastructure

- Standard agent templates
- Agent evaluation framework
- Workflow/schema validation tooling
- Multi-agent collaboration patterns
- Shared decision store across subagents

### Developer Experience

- CLI helper for installing subagents (`handy-subagents add <name>`)
- Workflow visualization
- Local execution/testing tools

---

## Contributing

Contributions are welcome. New subagents should follow the [Standard Subagent Structure](#standard-subagent-structure) and the project's core principles:

- avoid hidden assumptions — ask, don't guess
- define clear inputs and outputs
- back every output with a JSON Schema
- include at least one full worked example
- include validation rules
- explicitly define which decisions are blocking vs non-blocking

See `CONTRIBUTING.md` for the full contribution guide.

---

## Security

AI-generated outputs should always be reviewed before being used in production.

- Validate generated decisions before acting on them
- Review generated code and configuration changes
- **Never store secrets, API keys, or credentials in `.handy-subagents/` state files** — these files are plain JSON and are often committed to version control. Add `.handy-subagents/` to `.gitignore` if any project-specific sensitive context ends up there.
- Avoid blindly executing AI-generated commands

---

## License

MIT License. See `LICENSE` for details.

---

## Vision

Handy Subagents aims to become an open-source library for building reliable AI workflows on top of OpenCode.

The future of AI assistance is not more prompts.

It is:

- better workflows
- better reliability
- better collaboration
- better engineering practices

Handy Subagents is an exploration of how humans and AI can build better software together.
