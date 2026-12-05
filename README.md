# Unknown Discovery — Reverse Knowledge Discovery Engine

**English** | [简体中文](./README.zh-CN.md)

When solving a complex problem with AI, the hardest part is rarely finding an answer — it's **not knowing the exact term to ask for**.

Say you want an AI coding assistant to remember the architecture and business logic of a large codebase over time. If you only ask about "context management" or "RAG," most models will happily stay inside that box. Yet once you discover terms like **Codebase Indexing**, **Code Knowledge Graph**, or **Repository Mapping**, the entire solution space opens up.

**Unknown Discovery** is a modular, tool-agnostic Agent Skill built for **Unknown Unknowns**. Instead of answering inside the boundaries of your initial wording, it runs a structured, evidence-backed **Reverse Knowledge Discovery** loop: reframing the real problem, mining terminology and cross-domain paradigms you never mentioned, verifying them against external sources, pruning noise with a 25-point rubric, and converging on an actionable path forward.

> **Core Standard**: Success is never measured by how many fancy terms the AI lists, but by whether it uncovers **real knowledge entry points and better solution paths you couldn't see before**.

### How It Changes the Workflow

| Dimension | Standard AI Q&A | With Unknown Discovery |
| :--- | :--- | :--- |
| **Interaction** | `Ask question → Get answer` (bounded by your current vocabulary) | `Describe situation → Model problem → Mine unknown concepts → Expand paths → Validate & converge` |
| **Search Pattern** | `Known problem → Known keywords → Search → Answer` | `Fuzzy problem → Spot blind spots → Generate candidate terms → Build concept graph → Verify evidence → Find new paths` |
| **Capability Level** | Knowing answers / Knowing how to ask | **Discovering what you don't know you don't know** |

---

## 1. Architecture & 6-Stage Workflow

Rather than stuffing everything into one giant prompt, this skill is organized as a cyclical, budgeted 6-stage discovery engine:

```mermaid
flowchart TD
    U["Fuzzy Problem / Complex Goal"] --> A["Entry Router SKILL.md\n(Depth Routing: Skip / Level 1 / 2 / 3)"]
    A --> S1["1. Problem Modeling\nproblem-modeling\n(3-layer split + 5 elements + challenge framing)"]
    S1 --> S2["2. Concept Mining\nconcept-mining\n(5 unknown-term discovery strategies)"]
    S2 --> S3["3. Query Expansion\nquery-expansion\n(4-angle multi-dimensional queries)"]
    S3 --> S4["4. Knowledge Network Expansion\ncross-domain-discovery\n(Cross-domain isomorphism + 8-attribute graph)"]
    S4 --> S5["5. Evidence Validation\nknowledge-validation\n(External verification + 25-point pruning)"]
    S5 -->|"High-value new concept (≥20/25)\n& within exploration budget"| S3
    S5 -->|"Marginal decision value drops\n(convergence reached)"| S6["6. Solution Convergence\nsolution-convergence\n(Path comparison + first step + follow-ups)"]
    S6 --> OUT["Deliverables\nDiscovery Report + Knowledge Map + Exploration Log + Next-Step Options"]
```

### Stage Overview

| Stage | Workflow File | Input | Core Responsibility | Output |
| :--- | :--- | :--- | :--- | :--- |
| **1. Problem Modeling** | `workflows/problem-modeling.md` | Raw user description | Separate surface ask, root problem, and ultimate goal; surface hidden assumptions; challenge the original framing | Structured Problem Card + Reframed Problem |
| **2. Concept Mining** | `workflows/concept-mining.md` | Problem Card | Apply 5 discovery strategies to uncover professional terms and frameworks absent from the user's prompt | Candidate Knowledge Entry Points |
| **3. Query Expansion** | `workflows/query-expansion.md` | Candidate / looped concepts | Turn candidate terms (not raw user phrasing) into 4 types of search queries: definition, real cases, alternatives, and pitfalls | Query Plan + External Search Summaries |
| **4. Knowledge Network** | `workflows/cross-domain-discovery.md` | Search findings + root problem | Extract second-order terms from results, map cross-domain isomorphic solutions, and connect nodes with typed edges | 8-Attribute Knowledge Graph |
| **5. Evidence Validation** | `workflows/knowledge-validation.md` | Knowledge Graph + evidence | Run 5-question reality check, score candidates out of 25, prune buzzwords, and decide whether to loop or converge | Scored Ledger + Pitfall List + Loop Decision |
| **6. Solution Convergence** | `workflows/solution-convergence.md` | Validated pool + reframing | Compare 2–4 distinct paths, highlight disruptive findings first, propose a minimal first step, and offer 3–5 numbered next-step options | Report + Persistent Knowledge Map + Log |

---

## 2. Core Mechanisms

### 1. Five Unknown-Term Discovery Strategies (`references/discovery-strategies.md`)
How the engine generates search entry points the user didn't know existed:
1. **Semantic & Domain Aliases**: Find how academia, industry, and different ecosystems name the same problem (e.g., "AI remembering long chats" → `Context Engineering`, `Memory Consolidation`).
2. **Upstream & Downstream Mining**: Trace prerequisites upstream and evaluation, governance, or maintenance mechanisms downstream.
3. **Alternative Paradigms**: Force-search fundamentally different approaches to the same goal (e.g., vector DB → `BM25`, `Hybrid Search`, `GraphRAG`, `Agentic Search`).
4. **Cross-Domain Isomorphism**: Strip away industry jargon to find **isomorphic problems** already solved in software engineering, statistics, control theory, industrial engineering, management, or game theory.
5. **Counterfactual Exploration**: Assume the obvious approach fails completely and work backward to hidden root causes (e.g., infinite context still failing → `Lost in the Middle`, `Context Rot`).

### 2. Persistent Knowledge Graph (`references/concept-relationship-types.md`)
Instead of a flat list of buzzwords, discoveries are stored as an extensible concept network:
- **8 Node Attributes**: `Name (EN/ZH)`, `Source`, `Relations`, `Value`, `Evidence`, `Maturity`, `Applicability`, and `Exploration Status` (`unsearched / searched / verified / parked / excluded`).
- **6 Typed Relationships**: `upstream`, `downstream`, `depends_on`, `contains`, `replaces`, `complements`.
- **Incremental Reuse**: On follow-up sessions about the same topic, the agent reads the existing map first and expands incrementally without redundant searches.

### 3. 25-Point Filtering & Anti-Hallucination (`references/evidence-evaluation.md` & `search-methodology.md`)
Prevents unbounded term sprawl and fabricated jargon:
- **5 Scoring Dimensions (1–5 each, 25 total)**: `Relevance`, `Novelty`, `Leverage`, `Verifiability`, `Feasibility`.
- **Decision Tiers**:
  - `20–25`: Priority deep dive (eligible to loop back into Stage 3)
  - `15–19`: Keep as alternative or supporting path
  - `10–14`: Park in the knowledge map for later
  - `< 10`: Prune with explicit reason
- **Heuristic Exceptions**:
  - `🌟 Long-Term Disruptor`: Preserves high-novelty, high-leverage concepts even when current feasibility is low.
  - `⚠️ Pitfall Warning`: Keeps popular or user-assumed approaches that are bad fits, explicitly explaining why to avoid them.
- **Tool-Agnostic & Honest Degradation**: Delegates search to whatever tools the host agent has (web search, code search, MCP, browser). When offline, unverified items are explicitly tagged `[Pending External Verification - Model Knowledge]` — never fabricated.

### 4. Three-Level Depth Routing & Budgets (`SKILL.md`)
Matches exploration cost to problem complexity:
- **Skip**: Simple deterministic questions (e.g., "How to get array length in PHP") are answered directly.
- **Level 1 (Quick Scan)**: Stages 1 + 2 + lightweight Stage 6; surfaces 3–5 blind-spot concepts fast.
- **Level 2 (Deep Discovery — Default)**: Full 6-stage run with external verification, 25-point pruning, report, and persistent knowledge map.
- **Level 3 (Research Grade)**: Multi-round cyclical exploration (up to 2 hops per branch, max 3 rounds) plus full exploration log.
- **Stopping Rule**: Exploration stops when **new concepts yield diminishing decision value**, not when terms run out.

### 5. Actionable Follow-Up Options (`templates/discovery-report.md`)
Every report ends with **3–5 numbered, concrete next-step candidates** (`[Deep Dive]`, `[Build / Implement]`, `[Compare Paths]`, `[Expand Discovery]`) so you can simply reply with a number to keep going.

---

## 3. Repository Structure

```text
unknown-discovery/
├── SKILL.md                              # Entry point, trigger rules, depth routing & guardrails
├── README.md                             # English documentation (default)
├── README.zh-CN.md                       # Chinese documentation
├── workflows/                            # 6-stage Reverse Knowledge Discovery workflows
│   ├── problem-modeling.md               # Stage 1: Problem framing & assumption check
│   ├── concept-mining.md                 # Stage 2: 5-strategy candidate concept mining
│   ├── query-expansion.md                # Stage 3: Multi-angle search query expansion
│   ├── cross-domain-discovery.md         # Stage 4: Cross-domain mapping & concept graph
│   ├── knowledge-validation.md           # Stage 5: External evidence check & 25-point scoring
│   └── solution-convergence.md           # Stage 6: Path comparison, first step & follow-ups
├── references/                           # Progressive-disclosure methodology & rubrics
│   ├── discovery-strategies.md           # 5 discovery strategies & cross-domain table
│   ├── search-methodology.md             # Tool-agnostic search patterns & evidence tiers
│   ├── evidence-evaluation.md            # 25-point scoring rubric & exception rules
│   └── concept-relationship-types.md     # 8-attribute node schema & 6 edge types
├── templates/                            # Standardized output templates
│   ├── discovery-report.md               # Final report template (with numbered follow-ups)
│   ├── knowledge-map.md                  # Persistent knowledge map template (Mermaid + table)
│   └── exploration-log.md                # Round-by-round search & budget log template
└── evals/                                # Benchmark test suite
    └── test-cases.md                     # 5 cross-domain test cases & scoring rubric
```

---

## 4. Installation & Usage

This repository follows the standard Agent Skills layout (`SKILL.md` + modular `workflows/`, `references/`, `templates/`) and works across AI coding agents without vendor lock-in.

### Installation

#### Option A: Skills CLI (Recommended)

```bash
npx skills add BinaryAlan/unknown-discovery
```

#### Option B: Clone into Your Agent's Skills Directory

```bash
# Shared / Codex standard directory
git clone https://github.com/BinaryAlan/unknown-discovery.git ~/.agents/skills/unknown-discovery

# Claude Code
git clone https://github.com/BinaryAlan/unknown-discovery.git ~/.claude/skills/unknown-discovery

# Antigravity
git clone https://github.com/BinaryAlan/unknown-discovery.git ~/.gemini/config/skills/unknown-discovery
```

For **project-scoped** use, place it in `.agents/skills/unknown-discovery/` (or `.claude/skills/unknown-discovery/`) inside your repository.

#### Option C: Symlink for Local Customization

```bash
ln -s /path/to/unknown-discovery ~/.agents/skills/unknown-discovery
```

### Default Behavior

- **Triggering**: Automatically suggested on complex, ambiguous problems; can be invoked explicitly anytime; skipped on simple lookup questions.
- **Scope**: Balances direct solutions with cross-domain breakthroughs.
- **Outputs**: Structured report + 3–5 numbered next-step options in chat; Level 2/3 also saves or incrementally updates a knowledge map under `knowledge-maps/`.

### Example Prompts

- *"I'm building an AI pipeline to generate children's picture books, but the output feels toy-like and inconsistent. Run `unknown-discovery` to find the blind spots and industrial workflows I'm missing."*
- *"I don't know the right technical terms to search for this problem — run a Reverse Knowledge Discovery on: ..."*
- *"Run a Level 3 deep exploration on this startup idea and look for proven cross-industry alternatives."*
- *"Do a quick Level 1 scan on my design to spot the top 3–5 concepts I overlooked."*

---

## 5. Benchmarks & Evaluation (`evals/test-cases.md`)

Includes **5 cross-domain benchmark cases** and a 100-point rubric to verify genuine blind-spot discovery:

1. **Software Engineering / AI**: Long-term understanding of complex codebases (`Codebase Indexing`, `Code Knowledge Graph`, `Repository Mapping`).
2. **AIGC Production**: Upgrading an ad-hoc AI picture-book workflow into an industrial pipeline (`Character Consistency`, `Asset Management`, `Production Pipeline`).
3. **Content & Growth**: Reframing "how to write posts faster" into `Content Supply Chain`, `Growth Flywheel`, and `Content Repurposing`.
4. **AI Reliability**: Cross-domain isomorphic approaches to automated answer verification (`LLM-as-a-Judge`, unit testing, control theory, separation of duties).
5. **Depth-Control Negative Test**: Simple deterministic query ("How to get array length in PHP") verifying the skill cleanly skips heavy exploration.
