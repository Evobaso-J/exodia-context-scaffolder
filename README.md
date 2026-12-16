<p align="center">
  <img src="assets/exodia.png" alt="Exodia, the Forbidden One" width="320">
</p>

<h1 align="center">exodia-context-scaffolder</h1>

<p align="center">
  <b>AGENTS.md scaffolder for context engineering.</b><br>
  One-shot generator of a durable, agent-agnostic context tree for Claude Code, Cursor, Codex, Windsurf and Gemini CLI.
</p>

<p align="center">
  <a href="https://github.com/Evobaso-J/exodia-context-scaffolder/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Evobaso-J/exodia-context-scaffolder?color=f59e0b"></a>
  <a href="https://github.com/Evobaso-J/exodia-context-scaffolder/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/Evobaso-J/exodia-context-scaffolder/ci.yml?branch=main&label=ci"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-7c3aed"></a>
</p>

<p align="center"><em>"I have assembled all 5 special modules, all 5 pieces of the puzzle! Exodia! <strong>OBLITERATE</strong> token consumption!"</em></p>

<p align="center">
  <a href="#-why">Why</a> ·
  <a href="#-mental-model-l1--l2--l3">Mental model</a> ·
  <a href="#-the-5-modules">Modules</a> ·
  <a href="#-install">Install</a> ·
  <a href="#-modes-fresh--merge--incremental">Modes</a> ·
  <a href="#-customizing-the-layout">Config</a>
</p>

---

## 🧩 Why

A single `CLAUDE.md` / `AGENTS.md` grows into an unreadable pile that the agent reloads in full every turn.
`/exodia` splits the same knowledge into **a thin router plus five narrative modules**, each backed by
append-only data logs.

```mermaid
flowchart LR
    subgraph Before["😵 Before"]
        M["<b>AGENTS.md</b><br>everything, every turn"]
    end
    subgraph After["⚡ After /exodia"]
        R["<b>AGENTS.md</b><br>thin router"] --> A["architecture/"]
        R --> D["design-patterns/"]
        R --> G["glossary/"]
        R --> O["operations/"]
        R --> B["debugging/"]
    end
    Before ==>|/exodia| After
```

The router loads every turn; modules and logs load only when the task touches them. **Max two hops to any fact.**

---

## 🧠 Mental model: L1 / L2 / L3

`exodia` borrows Anthropic's Agent Skills loading pattern and applies it to per-repo context:

| Tier | What it is | Example | Loaded |
| :---: | --- | --- | --- |
| **L1** | The router. Small. Always loaded. | `AGENTS.md` | Every turn |
| **L2** | A module's narrative. Mid-size. Human-edited. | `context/architecture/ARCHITECTURE.md` | When the task touches that module |
| **L3** | Append-only data. Grepped, not read whole. | `decisions.jsonl`, `glossary.yaml` | When a specific entry is needed |

**Two-hop rule**: from L1, every fact is at most two more reads away. The router points to a module; the
module narrative either contains the answer (L2) or names the ledger that does (L3).

```mermaid
flowchart LR
    Q(["💬 'Why does auth live in the gateway?'"]) --> L1
    L1["<b>L1</b> · AGENTS.md<br>router"] -->|hop 1| L2["<b>L2</b> · ARCHITECTURE.md<br>narrative"]
    L2 -->|hop 2| L3[("<b>L3</b> · decisions.jsonl<br>adr_20260514_…")]

    classDef l1 fill:#7c3aed,stroke:#5b21b6,color:#fff
    classDef l2 fill:#f59e0b,stroke:#b45309,color:#1c1917
    classDef l3 fill:#fde68a,stroke:#b45309,color:#1c1917
    class L1 l1
    class L2 l2
    class L3 l3
```

---

## 🃏 What it looks like

After `/exodia` runs, your repo gets one router at the root and a five-module tree underneath:

```text
your-repo/
├── AGENTS.md                         ← L1 router
└── context/
    ├── architecture/
    │   ├── ARCHITECTURE.md           ← L2 narrative
    │   └── decisions.jsonl           ← L3 ledger
    ├── design-patterns/
    │   ├── DESIGN-PATTERNS.md
    │   ├── docs/<slug>.md
    │   └── reviews.jsonl
    ├── glossary/
    │   ├── GLOSSARY.md
    │   └── glossary.yaml
    ├── operations/
    │   ├── OPERATIONS.md
    │   └── variants.yaml
    └── debugging/
        ├── DEBUGGING.md
        └── playbooks.jsonl
```

<details>
<summary><b>L1 / router</b>: the routing tables in <code>AGENTS.md</code> (abbreviated)</summary>

<br>

```markdown
# AGENTS.md

<!-- exodia:section:overview -->
{one-paragraph project overview from the scan}

## Context Router

<!-- exodia:section:router -->
<!-- exodia:router:start -->
Route by task type. Read the relevant L2 module, then load L3 data (`.jsonl` / `.yaml`) only when needed. **Max 2 hops.**

| Task type                       | Load                                                |
| ------------------------------- | --------------------------------------------------- |
| System shape, boundaries        | `context/architecture/ARCHITECTURE.md`              |
| Conventions, code review rules  | `context/design-patterns/DESIGN-PATTERNS.md`        |
| Domain vocabulary               | `context/glossary/GLOSSARY.md`                      |
| Run / build / test / deploy     | `context/operations/OPERATIONS.md`                  |
| Footguns, known pitfalls        | `context/debugging/DEBUGGING.md`                    |
<!-- exodia:router:end -->

## Self-Update Rules

<!-- exodia:section:self-update -->
| Signal during conversation                                       | Target file                            | What to write |
| ---------------------------------------------------------------- | -------------------------------------- | ------------- |
| Codebase assumption corrected by user or by evidence             | L2 `.md` file for that area            | Update the incorrect section |
<!-- exodia:self-update:rows:start -->
| Architecture or design decision taken by the team                | `context/architecture/decisions.jsonl` | New ADR entry |
| PR review surfaces new check (prod break, near-miss)             | `context/design-patterns/reviews.jsonl`| New review entry |
| API contract changes or deprecated                               | `context/design-patterns/reviews.jsonl`| New entry tagged `migration` with `old_pattern` / `new_pattern` |
| Domain term clarified or new entity appears                      | `context/glossary/glossary.yaml`       | New or updated term |
| Variant-specific behavior confirmed                              | `context/operations/variants.yaml`     | New entry under the relevant variant |
| Reproducible behaviour worth a future debugger's time            | `context/debugging/playbooks.jsonl`    | New playbook entry |
<!-- exodia:self-update:rows:end -->
```

</details>

<details>
<summary><b>L2 / narrative</b>: a focused module README, not a wiki dump</summary>

<br>

`context/architecture/ARCHITECTURE.md`:

```markdown
## Overview

<!-- exodia:section:overview -->
Two-service split: `api/` (FastAPI) handles request routing and auth;
`worker/` (Celery) owns long-running ingest. Shared schema in `packages/contracts/`.

## Boundaries

<!-- exodia:section:boundaries -->
- `api/` never imports from `worker/`. Communication is queue-only.
- Database access from `api/` is read-mostly; writes go through the worker.
```

</details>

<details>
<summary><b>L3 / ledger</b>: one append-only line per entry</summary>

<br>

Each entry conforms to the schema declared on line 1 of the file:

```jsonl
# context/architecture/decisions.jsonl
{"id":"adr_20260514_103211_a4f2","title":"Move auth to gateway","status":"active","context":"Per-service JWT validation was duplicated across 4 services.","decision":"Validate at the gateway only; downstream services trust the gateway-injected user header.","rationale":"Centralizing cut latency variance and unblocked rate limiting.","consequences_positive":"One place to rotate keys; uniform 401 behaviour.","consequences_negative":"Gateway is now a hard dependency for local dev.","supersedes":null,"date":"2026-05-14"}
```

</details>

---

## 📚 The 5 modules

Each module answers one question, and no two overlap.

| Module | Answers | L3 ledger |
| --- | --- | --- |
| 🏛️ `architecture/` | **What the system *is*** | `decisions.jsonl` |
| 📐 `design-patterns/` | **How to write code here** | `reviews.jsonl` |
| 📖 `glossary/` | **The words you have to know** | `glossary.yaml` |
| 🛠️ `operations/` | **How to run / build / test / deploy** | `variants.yaml` |
| 🐛 `debugging/` | **What bites you** | `playbooks.jsonl` |

- **`architecture/`**: the shape of the codebase: services, boundaries, data flow, build topology. L2 prose answers "what's where and why". `decisions.jsonl` is ADR-lite: one append-only entry per architectural decision, capturing the *why* so future sessions don't relitigate it.
- **`design-patterns/`**: conventions and review rules. The L2 `DESIGN-PATTERNS.md` holds only short guardrails (2-3 lines per topic); detailed explanations live in `design-patterns/docs/<slug>.md` and are linked from the L2. Section headings inside the L2 are model-derived from the scan, not a fixed list. `reviews.jsonl` logs lessons surfaced in code review: "this PR almost shipped X, the fix is Y".
- **`glossary/`**: domain terms, abbreviations, and the names this codebase uses for things that have other names elsewhere. `glossary.yaml` is the source of truth; the L2 narrative explains the high-trust ones in context.
- **`operations/`**: commands, environment knobs, gotchas in the dev loop. `variants.yaml` captures behavior that differs across environments or feature flags, so the agent knows "in staging this flag is off" without you re-explaining each time.
- **`debugging/`**: known pitfalls, fragile spots, recurring bug shapes. `playbooks.jsonl` is append-only: one entry per root cause, with the smell, the diagnosis, and the fix.

---

## ⚡ Install

`exodia` is a single Claude Code skill. Clone it at the [latest release tag](https://github.com/Evobaso-J/exodia-context-scaffolder/releases/latest) into your personal skills dir:

```bash
LATEST=$(git ls-remote --tags --sort=-v:refname https://github.com/Evobaso-J/exodia-context-scaffolder 'v*' | head -1 | sed 's@.*refs/tags/@@')
git clone --depth 1 --branch "$LATEST" https://github.com/Evobaso-J/exodia-context-scaffolder ~/.claude/skills/exodia
```

Restart Claude Code (or open a new session). Run `/exodia` in any repo.

> [!WARNING]
> The directory name (`exodia`) must match the skill name in `SKILL.md` frontmatter; do not rename it.

> [!NOTE]
> **Runtime requirement:** Node.js (current LTS). The skill's CLI helpers are authored in `src/` (TypeScript)
> and ship pre-built to `dist/`, so no `npm install` is needed to run the skill.

## 🎯 Usage

```bash
cd ~/your-repo
# Open Claude Code, then:
/exodia
```

```mermaid
flowchart LR
    S["🔍 Scan<br>the repo"] --> C["🗂️ Propose<br>categories"]
    C --> D["✍️ Draft each module<br>section by section"]
    D --> V{"accept / edit / reject<br>every ## heading"}
    V --> R["🧭 Emit<br>the router"]
```

Re-running on an already-scaffolded repo automatically enters incremental mode. Full interview protocol: [`SKILL.md`](SKILL.md).

## 🔁 Modes: Fresh / Merge / Incremental

Preflight classifies the target repo and picks the flow:

```mermaid
flowchart TD
    P{"Preflight:<br>what's in the repo?"}
    P -->|nothing| F["🌱 <b>Fresh</b><br>full scaffold from scratch"]
    P -->|monolithic AGENTS.md / CLAUDE.md| M["🔀 <b>Merge</b><br>split on ##, route by keyword,<br>replace with a thin router"]
    P -->|exodia:section: markers| I["🔁 <b>Incremental</b><br>diff auto-filled sections only"]
```

| Mode | Trigger | What happens |
| --- | --- | --- |
| 🌱 **Fresh** | No existing `AGENTS.md`, `CLAUDE.md`, or context tree | Full scaffold from scratch. |
| 🔀 **Merge** | A monolithic `AGENTS.md` or `CLAUDE.md` exists | With explicit consent, exodia splits it on `##`, routes each heading into a category by keyword match, and replaces the original with a thin router. Content moves, not deleted. |
| 🔁 **Incremental** | Any top-level dir containing `<!-- exodia:section:` markers | Detected as an existing exodia tree. Diffs only touch auto-filled sections; user-edited prose is preserved. |

## 📓 Self-update

Every emitted `AGENTS.md` ships with a routing table that tells future sessions where to log new knowledge
(bug root causes, footguns, architecture decisions, PR review lessons, domain terms, variant behavior).

```mermaid
flowchart LR
    N(["💡 New insight<br>during a session"]) --> Q{"Same topic already<br>added on this branch?<br>(git diff vs default branch)"}
    Q -->|yes| U["✏️ Replace that entry"]
    Q -->|no| A["➕ Append a new entry"]
    U & A --> MG["🔒 Merged:<br>entry is settled"]
    MG -.->|later branch| SP["Supersede via<br>a new entry"]
```

- Each entry gets an ID of the form `{type}_{YYYYMMDD}_{HHMMSS}_{4hex}`.
- On the current branch, a new insight on the same topic replaces the entry the same branch added earlier, so one branch produces one entry per topic.
- Once merged, the entry is settled: only a later branch can supersede it.
- Agents append without asking, and the user can always revert via git.

Full signal-to-file mapping and write rules: [`rules/self-update.md`](rules/self-update.md).

## 🛠 Customizing the layout

The default layout (canonical 5 modules under `context/`) covers most repos. For richer setups, like a
canonical set under `docs/project/` plus a sibling handbook category at `docs/handbook/glossary/`, drop an
opt-in `exodia.config.yaml` at the repo root before the `/exodia` run.

| | |
| --- | --- |
| **Sparse** | Encode only the diff from defaults. |
| **One-shot** | Consumed at first run, ignored on re-runs. |
| **Throwaway** | Delete once the scaffolded tree is committed. |

You can always create an `exodia.config.yaml` after the first run to reshape your current structure.

```yaml
context_dir: docs/project
categories:
  operations: { drop: true }
  releases:
    path: docs/releases
    custom: true
    description: "Release notes per published version"
    l3: [release_notes.jsonl]
```

Copy-pasteable: [`examples/exodia.config.yaml`](examples/exodia.config.yaml) (full monorepo example) or
[`examples/exodia.config.minimal.yaml`](examples/exodia.config.minimal.yaml) (smallest useful override).
Full schema, canonical category names, path semantics, and validation rules: [`docs/config.md`](docs/config.md).

---

## 🧱 Core principles

Inherited from [`digital-brain-skill`](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/tree/main/examples/digital-brain-skill), adapted to per-repo agent context:

| # | Principle | In one line |
| :---: | --- | --- |
| 1 | **Progressive disclosure** | Context budget scales with task scope, not with repo size. |
| 2 | **Append-only data** | The history of how understanding evolved is the artifact. |
| 3 | **Module separation** | Loading one module gets a coherent slice, not a grab bag. |
| 4 | **Platform agnostic** | No lock-in: every agent reads the same files. |
| 5 | **Two-hop rule** | A hard ceiling on lookup depth. |

<details>
<summary><b>1. Progressive disclosure</b></summary>

<br>

An agent pays for every token it loads, every turn. A monolithic `AGENTS.md` forces the model to reread the whole thing even when the task only touches one corner of the codebase. Exodia tiers the context so cost matches relevance: the router loads every turn (cheap, always-on map of the repo), a module's narrative loads only when the task touches that module, and an append-only ledger is grepped for the one entry that matters instead of read whole. The payoff is a context budget that scales with task scope, not with repo size.

</details>

<details>
<summary><b>2. Append-only data</b></summary>

<br>

Ledgers (`decisions.jsonl`, `reviews.jsonl`, `playbooks.jsonl`, etc.) are never deleted. When an entry becomes obsolete, its `status` flips to `archived` (or, for ADRs, `superseded` with a `supersedes: <id>` pointer to the replacement) and a new entry is appended. Within a single branch, an entry on the same topic is replaced in-place so one branch produces one entry per topic; once that branch merges, the entry is settled and a later branch can only supersede it via a new appended entry. The history of how the team's understanding evolved is the artifact: you can read the ledger and see *why* the current answer is the current answer, not just *that* it is.

</details>

<details>
<summary><b>3. Module separation</b></summary>

<br>

The five modules (`architecture`, `design-patterns`, `glossary`, `operations`, `debugging`) are chosen so each answers a different question and they do not overlap: "what the system is", "how to write code here", "what the words mean", "how to run it", "what bites you". An architectural decision lives in `architecture/decisions.jsonl`, not smeared across a debugging playbook; a runbook gotcha lives in `operations/`, not in a glossary entry. The payoff is that an agent loading one module gets a coherent slice of context, not a grab bag, and edits in one module never silently drift the meaning of another.

</details>

<details>
<summary><b>4. Platform agnostic</b></summary>

<br>

The output follows the agents.md convention: a root `AGENTS.md` plus a plain-Markdown `context/` tree, no proprietary frontmatter, no tool-specific directives. Claude Code, Cursor, Codex, Windsurf, Gemini CLI, and anything else that respects the convention read the same files with no adapter. The payoff is no lock-in: switching agents (or running several side by side) does not require regenerating the context tree.

</details>

<details>
<summary><b>5. Two-hop rule</b> (exodia-specific)</summary>

<br>

From the router (L1), any fact in the tree is at most two more file reads away: read the module narrative (L2), and if the answer is not in the prose, the prose names the ledger (L3) that has it. This is a hard ceiling on lookup depth, which keeps both humans and agents from rabbit-holing through chains of cross-references. If you find yourself wanting a third hop, that is a signal to flatten: either promote the fact into the module narrative or split the module.

</details>

---

## 🙏 Credits

Inspired by **[muratcankoylan/Agent-Skills-for-Context-Engineering: digital-brain-skill](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering/tree/main/examples/digital-brain-skill)**, which applies progressive disclosure (Anthropic's Agent Skills loading pattern) to personal-knowledge context. `exodia-context-scaffolder` ports the same L1/L2/L3 lazy-load idea to per-repo agent context, packaged as a one-shot scaffolder centered on five canonical modules.

## 📜 License

MIT. See [LICENSE](LICENSE).
