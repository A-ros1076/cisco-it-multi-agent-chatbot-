# Cisco IT Support Multi-Agent Chatbot

**NovaBridge Solutions** | BUS 118s Capstone Project, Spring 2026 | San José State University

A LangGraph-orchestrated agentic AI prototype that automates Tier 1 IT support for Cisco employees. Four specialized agents collaborate to handle policy questions, password resets, and hardware escalations with RAG-grounded answers, MCP-powered workflows, and structured ticket generation.

---

## Quick Stats

| Metric | Value |
|--------|-------|
| Test cases | 47 |
| Pass rate | 100% |
| Avg response time | 1.43s |
| Agents | 4 (Intake, Knowledge, Workflow, Escalation) |
| Knowledge base | 7 markdown docs, 63 vectors |
| Stack | GPT-4o-mini, LangGraph, ChromaDB, MCP Toolbox |

---

## Architecture

The system follows a hub-and-spoke Supervisor pattern. Every user message enters through the Intake Agent, which classifies intent and routes to the appropriate specialist. The Supervisor (a LangGraph StateGraph with conditional edges) manages routing. Each agent is a self-contained compiled graph imported by the Supervisor at runtime.

**Data flow:** User Message → Intake Agent (classify) → Supervisor (route) → Worker Agent (execute) → Response

| Agent | Role | Pattern | Key Components |
|-------|------|---------|----------------|
| Intake | Classifier | Constrained classification | GPT-4o-mini, single-word router |
| Knowledge | RAG retrieval | Retrieval-Augmented Generation | ChromaDB (63 vectors), top-4 retrieval |
| Workflow | Tool execution | Tool-calling with guardrails | MCP Toolbox + SQLite, audit logging |
| Escalation | Ticket generation | Structured JSON extraction | P1-P4 severity, SLA mapping |

See [`docs/System_Design_Document.docx`](./docs/) for the full architecture write-up.

---

## Repository Structure

```
.
├── README.md                          (this file)
├── notebooks/                         (Colab notebooks for each agent)
│   ├── Intake_Agent.ipynb            (intent classifier)
│   ├── Knowledge_Agent.ipynb         (RAG pipeline)
│   ├── Workflow_Agent.ipynb          (MCP Toolbox integration)
│   ├── Escalation_Agent.ipynb        (ticket generation)
│   ├── Supervisor.ipynb              (LangGraph orchestration)
│   ├── Test_Suite.ipynb              (47 test cases)
│   └── Demo_Scenarios.ipynb          (3 scripted demo flows)
├── knowledge_base/                    (Cisco IT documentation, RAG source corpus)
│   ├── 01_password_and_account_management.md
│   ├── 02_vpn_and_network_access.md
│   ├── 03_software_and_tools.md
│   ├── 04_device_management_and_byod.md
│   ├── 05_it_support_and_escalation.md
│   ├── 06_security_policies.md
│   └── 07_onboarding_and_offboarding.md
├── demo/                              (interactive front end)
│   └── cisco-demo.html               (employee-facing chat UI for demos)
├── docs/                              (deliverables and documentation)
│   ├── System_Design_Document.docx
│   └── Team_Presentation_Playbook.docx
├── slides/                            (presentation deck)
├── wireframes/                        (UX wireframes)
└── .gitignore
```

---

## How to Run

### Prerequisites

- Google Colab account with access to a shared Drive
- OpenAI API key (set as Colab secret `OPENAI_API_KEY`)
- All 7 markdown files from `knowledge_base/` uploaded to Drive

### Run the system

1. Upload the `notebooks/` and `knowledge_base/` folders to your shared Google Drive
2. Update the `CAPSTONE_DIR` path at the top of each notebook to match your Drive structure
3. Open `Supervisor.ipynb` in Colab
4. Run all cells top-to-bottom
5. The Supervisor will import the four agent graphs, build the StateGraph, and run the demo cells

### Run the test suite

Open `Test_Suite.ipynb` and run all cells. Expect 47/47 passing tests with ~1.43s average response time.

### Run the demo

Open `Demo_Scenarios.ipynb` for a clean, formatted run of the three presentation scenarios (suitable for screen recording).

For the front-end demo, open `demo/cisco-demo.html` in a browser. No server required, all interactions are mocked client-side.

---

## Test Results

| Component | Tests | Passed | Accuracy | Avg Time |
|-----------|-------|--------|----------|----------|
| Intake Agent | 20 | 20 | 100% | 0.54s |
| Knowledge Agent | 9 | 9 | 100% | 2.54s |
| Workflow Agent | 6 | 6 | 100% | 1.70s |
| Escalation Agent | 6 | 6 | 100% | 1.64s |
| Supervisor (E2E) | 6 | 6 | 100% | 1.84s |
| **Total** | **47** | **47** | **100%** | **1.43s** |

Highlights:
- 20/20 intent classification accuracy (zero misroutes)
- 6/6 security guardrails (every unauthorized action blocked)
- P1-P4 severity classification accuracy across all escalations

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| LLM | OpenAI GPT-4o-mini |
| Embeddings | OpenAI text-embedding-3-small (1536d) |
| Vector Store | ChromaDB (persistent, local) |
| Orchestration | LangGraph (StateGraph + conditional edges) |
| MCP Server | Google MCP Toolbox for Databases v0.30.0 |
| Database | SQLite (employee records for workflow tools) |
| Environment | Google Colab + Shared Drive |
| Front End | Vanilla HTML/CSS/JS (cisco-demo.html) |

---

## Team

**NovaBridge Solutions**

- Angelo Rosario
- Iida Korhonen
- William Kittinger
- Jet Lau
- Kateleen Vang
- Alondra Brisuela Gonzalez

---

## Industry Research

We benchmarked against three companies in the enterprise AI assistant space:

| Vendor | Category | Strength | Gap |
|--------|----------|----------|-----|
| Glean | Enterprise Search | Deep, permission-aware search across SaaS apps | Read-only, no workflow execution |
| ServiceNow Now Assist | ITSM AI | Native ticket generation and routing | Locked to ServiceNow platform |
| Cisco CIRCUIT | Internal Benchmark | Already deployed inside Cisco | Single-agent, no specialized routing |

**Our position:** A lightweight multi-agent chatbot combining RAG breadth with workflow execution and structured escalation, built on open frameworks for modularity.

---

## AI Usage Disclosure

Claude (Anthropic) was used to assist with research, code generation, and document drafting for this project. All outputs were reviewed, tested, and validated by the student team. This disclosure is included in the System Design Document and presentation deck.

---

## License

This is a student capstone project for educational purposes. Cisco branding and references are used illustratively for the project scenario; this is not an official Cisco product.

---

*BUS 118s — Spring 2026 — San José State University*
