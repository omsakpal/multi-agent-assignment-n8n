# 🤖 Multi-Agent Systems Assignment 1
### Design and Demonstrate a Simple Multi-Agent Collaboration System

> An end-to-end educational workflow built in **n8n** that explains, simulates, and demonstrates the Supervisor-Worker multi-agent pattern — from theory to live execution.

---

## 📋 Table of Contents

- [Overview](#overview)
- [What You'll Learn](#what-youll-learn)
- [Workflow Architecture](#workflow-architecture)
- [Agent Roles](#agent-roles)
- [Messaging Flow](#messaging-flow)
- [Tools Used](#tools-used)
- [Live Simulation](#live-simulation)
- [Getting Started](#getting-started)
- [Hands-On Exercise](#hands-on-exercise)
- [Key Takeaways](#key-takeaways)

---

## Overview

This assignment walks through the fundamentals of **Multi-Agent Systems** using a fully executable n8n workflow. It contrasts single-agent and multi-agent approaches, then demonstrates a real Supervisor-Worker pattern where three specialized agents collaborate to research, summarize, and verify a complex query.

**Example task simulated:**
> *"Research recent advances in quantum computing and produce a verified summary."*

The Supervisor decomposes this into sub-tasks, delegates to worker agents, collects results, and returns a confidence-scored final answer — all tracked step by step.

---

## What You'll Learn

| # | Module | Description |
|---|--------|-------------|
| 1 | Single vs Multi-Agent | Why multi-agent systems outperform single agents at scale |
| 2 | Core Roles & Goals | Supervisor and Worker agent responsibilities |
| 3 | Messaging Flow | How agents communicate via structured messages |
| 4 | Tools in Agent Systems | The external functions agents call to act on the world |
| 5 | Live Supervisor Simulation | Watch a Supervisor decompose and delegate a real task |
| 6 | Worker Agent Execution | Research, Summarization, and Verification agents in action |
| 7 | Aggregation & Final Output | How results are merged and quality-scored |

---

## Workflow Architecture

```
User
 │
 ▼
┌─────────────────────────────────┐
│         SUPERVISOR AGENT        │
│  • Receives task                │
│  • Decomposes into sub-tasks    │
│  • Delegates to workers         │
│  • Aggregates final result      │
└───────┬─────────┬───────────────┘
        │         │         │
        ▼         ▼         ▼
  ┌──────────┐ ┌──────────┐ ┌──────────────┐
  │ Research │ │Summarize │ │ Verification │
  │  Agent   │→│  Agent   │→│    Agent     │
  │  🔍      │ │  📝      │ │     ✅       │
  └──────────┘ └──────────┘ └──────────────┘
        │         │               │
        └─────────┴───────────────┘
                  │
                  ▼
         Supervisor aggregates
                  │
                  ▼
           Final Answer → User
```

**Execution order:** Sequential with handoff (each agent depends on the previous agent's output)

---

## Agent Roles

### 🧠 Supervisor Agent
| Property | Detail |
|----------|--------|
| **Goal** | Orchestrate the workflow and return a coherent final result |
| **Responsibilities** | Decompose tasks, delegate, monitor, aggregate |
| **Tools** | `task_planner`, `message_router`, `result_aggregator`, `quality_checker` |

### 🔍 Research Agent
| Property | Detail |
|----------|--------|
| **Goal** | Return relevant, factual raw data on the assigned topic |
| **Input** | Topic / query string |
| **Output** | Sources, raw content, credibility scores |
| **Tools** | `web_search`, `arxiv_lookup`, `url_scraper` |

### 📝 Summarization Agent
| Property | Detail |
|----------|--------|
| **Goal** | Condense long-form content into a concise, structured summary |
| **Input** | Raw research content |
| **Output** | Summary + 5 key bullet points |
| **Tools** | `text_chunker`, `llm_summarizer`, `key_point_extractor` |

### ✅ Verification Agent
| Property | Detail |
|----------|--------|
| **Goal** | Fact-check claims and assign confidence scores |
| **Input** | Summary with claims |
| **Output** | Verified claims, confidence scores, flagged items |
| **Tools** | `fact_check_api`, `cross_reference_search`, `confidence_scorer` |

---

## Messaging Flow

Agents communicate via **structured message objects**. Every message includes:

```json
{
  "task_id": "task_001_research",
  "from": "supervisor",
  "to": "research_agent",
  "task_type": "web_research",
  "payload": {
    "query": "Quantum computing breakthroughs 2024",
    "max_sources": 5
  },
  "priority": "high",
  "deadline_ms": 15000,
  "callback": "supervisor/results/research"
}
```

**Full message lifecycle:**

```
User → Supervisor        (task assignment)
Supervisor → Research    (delegated sub-task)
Research → Supervisor    (results + sources)
Supervisor → Summarizer  (forwarded research output)
Summarizer → Supervisor  (condensed summary)
Supervisor → Verifier    (forwarded summary)
Verifier → Supervisor    (verified claims + confidence)
Supervisor → User        (final consolidated answer)
```

---

## Tools Used

Tools are external functions agents call to act beyond text generation.

| Category | Tools |
|----------|-------|
| 🔎 **Information Retrieval** | `web_search`, `database_query`, `document_reader` |
| 💻 **Code Execution** | `python_executor`, `bash_runner`, `github_api` |
| 📊 **Data Processing** | `text_chunker`, `json_parser`, `csv_analyzer` |
| 📤 **Communication** | `email_sender`, `slack_notifier`, `report_generator` |
| ✔️ **Verification** | `fact_checker`, `confidence_scorer`, `plagiarism_check` |

---

## Live Simulation

The workflow simulates a complete end-to-end run on this query:

> **"Research recent advances in quantum computing and produce a verified summary."**

**Simulated output metrics:**

| Metric | Value |
|--------|-------|
| Total agents involved | 4 (1 supervisor + 3 workers) |
| Total tool calls made | 9 |
| Sources found | 4 credible sources |
| Raw content | 312 words |
| Final summary | 89 words (3.5× compression) |
| Claims verified | 5 / 5 |
| Claims flagged | 0 |
| Overall confidence | **0.95** |
| Total processing time | 8,100 ms |

**Final verified summary produced:**
> *Quantum computing achieved major milestones in 2024. Google's Willow chip reached 105-qubit computation with significantly reduced error rates. IBM expanded its Quantum Network to over 100 cloud-accessible systems worldwide. Microsoft made progress on topological qubits. Surface code error correction emerged as the most validated fault-tolerance approach, confirmed by 12+ peer-reviewed studies.*

---

## Getting Started

### Prerequisites
- [n8n](https://n8n.io/) (self-hosted or cloud) — v1.0+
- No external API keys required (all nodes use simulated data)

### Import the Workflow

1. Clone or download this repository
2. Open your n8n instance
3. Go to **Workflows → Import**
4. Upload `Multi-Agent_Systems_Assignment_1_.json`
5. Click **Execute Workflow** to run the full simulation

### Workflow Nodes

The workflow contains **13 sequential nodes**, each representing one learning module. You can inspect the output of any node individually by clicking it after execution.

---

## Hands-On Exercise

After running the workflow, complete these three tasks:

**Task 1 — Draw the Diagram**
Redraw the Supervisor-Worker coordination diagram from memory. Label each agent, their tools, and the direction of message flow.

**Task 2 — Extend the System**
Add a fourth worker agent to the workflow. Ideas:
- 🌍 **Translation Agent** — translates the final summary into another language
- 📈 **Trend Agent** — identifies whether the topic is growing or declining
- 🗂️ **Citation Agent** — formats sources into APA/MLA citation style

**Task 3 — Reflection Questions**
1. Why does the Supervisor use a sequential plan here rather than running all three agents in parallel?
2. What happens if the Research Agent fails? How would you modify the Supervisor to handle retries?
3. What would change if the workers could communicate directly with each other instead of only through the Supervisor?

---

## Key Takeaways

- **Single agents** handle tasks sequentially and are limited by context window size
- **Multi-agent systems** enable parallelism, specialization, and resilience
- The **Supervisor-Worker pattern** is the most common multi-agent architecture
- Agents communicate through **structured messages** with explicit routing and callbacks
- **Tools** are what allow agents to act on the world, not just generate text
- The Supervisor is responsible for **task decomposition, delegation, monitoring, and aggregation**
- Worker agents are **stateless** — they don't know about each other, only the Supervisor does

---

## Project Structure

```
📁 multi-agent-systems-assignment-1/
├── README.md
└── Multi-Agent_Systems_Assignment_1_.json   ← n8n workflow file
```

---

## Tags

`multi-agent` · `AI` · `education` · `assignment` · `n8n` · `supervisor-worker` · `LLM` · `agent-systems`

---

*Built as an educational demonstration of Multi-Agent Systems fundamentals.*
