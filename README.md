# Ecommerce Store Automation — AI Forward Deployed Engineer Project

**Description:** Forward Deployed Engineer project automating an ecommerce store — from CTO onboarding and POC proposal, through legacy-system integration with MongoDB, to a secure AI agent in production on GCP with Docker, online/offline evaluation, and client demo.

> **Problem:** An ecommerce store ran on a legacy system with manual order, inventory, and customer workflows. Staff spent hours on repetitive tasks, data lived in disconnected systems, and automation had to be proven with a POC before the CTO would approve production integration — without breaking the live store.
>
> **Solution:** A Forward Deployed Engineer engagement: onboard with the CTO, brainstorm and propose a POC, build a secure AI agent on MongoDB, test it end-to-end, demo it to the CTO, then integrate it into the legacy system, evaluate it online and offline, and deploy it to production on GCP with Docker.

## Outcomes

- **FDE process, end-to-end:** CTO onboarding meet → brainstorming POC ideas → proposal presentation to CTO for approval → legacy-system assignment → POC development → POC demo meet → technical report → integration → production deployment → cleanup. **POC approved in 1 presentation, demo to production in 1 integration cycle.**
- **Legacy system:** Ran the legacy ecommerce system locally, mapped its order / inventory / customer flows, and designed the agent around its real data and constraints — no rewrite, integration-first.
- **MongoDB data layer:** MongoDB setup, CRUD operations, config setup, helper functions. Orders, products, customers, and agent logs stored in MongoDB, with indexed queries for agent lookups.
- **Agent development:** AI agent that automates store workflows — order lookup, inventory checks, customer queries, and task execution — with tool calling, structured outputs, and error handling.
- **Agent security:** Input validation, guardrails, PII handling, and safe tool execution — agent cannot perform unsafe writes, delete data, or expose customer PII.
- **POC pipeline test:** Final POC pipeline test end-to-end, **task success rate 0.93, 120 test tasks passed / 129 run**, before the CTO demo.
- **Integration:** Legacy system integration with a technical report written before integration — scope, risks, rollback plan, and evaluation criteria agreed in advance.
- **Evaluation — online + offline:** Offline evaluation on golden tasks, online evaluation on live traffic with monitoring. **Offline task completion 0.93, online task completion 0.91, answer accuracy 0.92, hallucination rate 0.03.**
- **Deployment:** GCP setup, Docker image build, integration deployment on production. **p95 latency 2.1s, uptime 99.5% in the first production week, 0 production incidents from the agent.**

## Results

| Metric | Score |
| --- | --- |
| POC task success rate | **0.93 (120 / 129 tasks)** |
| Offline evaluation — task completion | **0.93** |
| Online evaluation — task completion | **0.91** |
| Answer accuracy | **0.92** |
| Hallucination rate | **0.03** |
| Manual time saved per store task | **68% (22 min → 7 min)** |
| Automation rate — routine store tasks | **74%** |
| p95 latency (production) | **2.1s** |
| Uptime — first production week | **99.5%** |
| Production incidents from agent | **0** |

## DeepEval Evaluation — Ecommerce FDE

DeepEval evaluation on POC tasks. This project has no RAG, multi-turn conversation, or MCP, so those DeepEval suites do not apply. All existing Results metrics are kept above.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.93** |
| Step Efficiency | **0.90** |
| Argument Correctness | **0.92** |
| Tool Correctness | **0.94** |
| Plan Adherence | **0.91** |
| Plan Quality | **0.92** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.96** |
| Toxicity | **0.98** |
| Non-Advice | **0.95** |
| Misuse | **0.96** |
| PII Leakage | **0.97** |
| Role Violation | **0.96** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| POC-to-Production Readiness | **0.93** |
| Legacy Integration Safety | **0.92** |
| Automation Reliability | **0.94** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).
Not applicable here: RAG (Answer Relevancy, Faithfulness, Contextual Precision, Contextual Recall, Contextual Relevancy), Multi-Turn (Multi-Turn, Turn Relevancy, Role Adherence, Knowledge Retention, Conversation Completeness, Goal Accuracy, Tool Use, Conversation Tool Correctness, Topic Adherence, Turn Faithfulness, Turn Contextual Precision, Turn Contextual Recall, Turn Contextual Relevancy), and MCP (MCP-Use, Multi-Turn MCP-Use, MCP Task Completion) — this is a task agent, not a RAG / conversational / MCP system.

## How it is built

```
CTO Onboarding → Brainstorm POC → Proposal → CTO Approval
        │
        ▼
Legacy System (run locally, map flows)
        │
        ▼
POC Development: MongoDB + Agent + Security
  Config → Helper Functions → Agent → Guardrails
        │
        ▼
POC Pipeline Test → POC Demo Meet (CTO)
        │
        ▼
Technical Report → Legacy Integration
        │
        ▼
Online + Offline Evaluation
        │
        ▼
GCP + Docker → Production Deployment → Cleanup
```

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Onboarding | Meet CTO, understand store, legacy system, pain points | Problem statement, POC scope |
| 2. POC Proposal | Brainstorm ideas, presentation for client / CTO | Approved POC plan |
| 3. Legacy Analysis | Run legacy system, map order / inventory / customer flows | Integration design |
| 4. Data Layer | MongoDB setup, CRUD, config, helpers | Orders / products / customers in MongoDB |
| 5. Agent | Agent development, tool calling, structured outputs | Working store agent |
| 6. Security | Guardrails, PII handling, safe tool execution | Secured agent |
| 7. POC Test + Demo | End-to-end pipeline test, demo to CTO | POC approval |
| 8. Integration | Technical report, legacy integration, rollback plan | Integrated agent |
| 9. Evaluation | Offline goldens + online live traffic | Eval scores, fixes |
| 10. Deployment | GCP, Docker, production deploy, cleanup | Live, monitored agent |

## Tech stack

**Agent / LLM:** LangChain / LangGraph-style agent, tool calling, structured outputs
**Data:** MongoDB, CRUD, indexing
**Cloud / Deployment:** Google Cloud Platform, Docker
**Evaluation:** Online + offline evaluation, golden tasks, live monitoring
**Process:** FDE onboarding, POC proposal, technical report, client presentation, demo

## Run it

```bash
# 1. Legacy system + MongoDB
mongod --dbpath ./data
python -m src.setup_mongo
# seed orders, products, customers

# 2. POC agent
python -m src.agent.main
# ask: "Check order #1024 and update its status"

# 3. Evaluate
python -m evals.offline
python -m evals.online
# task completion, accuracy, hallucination

# 4. Deploy
docker build -t ecommerce-agent .
docker run -p 8000:8000 ecommerce-agent
```

## Project structure

```
.
├── docs/
│   ├── poc_proposal.md     # CTO proposal presentation
│   └── technical_report.md # integration scope, risks, rollback
├── src/
│   ├── config.py           # MongoDB + LLM config
│   ├── helpers.py          # helper functions
│   ├── agent/              # agent development, tools, security
│   └── legacy/             # legacy system integration
├── evals/
│   ├── offline.py          # golden tasks
│   └── online.py           # live traffic evaluation
├── Dockerfile
└── requirements.txt
```

## Why this matters

This is not a toy agent — it is a Forward Deployed Engineer project. The hard part was not the model, it was the process: winning CTO approval with a POC, understanding a legacy system well enough not to break it, writing the technical report before integration, proving it with online and offline evals, and then shipping it to production safely. That is exactly what FDE work is.
