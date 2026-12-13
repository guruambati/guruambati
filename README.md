# Hi, I'm Guru 

## Senior SDET • AI Quality Engineer • Test Infrastructure • LLM Evaluation

[Portfolio](https://guruambati.github.io/ai-qa-portfolio/) · [Résumé (PDF)](https://guruambati.github.io/ai-qa-portfolio/Guru-Ambati-Resume.pdf)

I've spent the last decade building quality platforms for banking, cybersecurity, insurance, and cloud-native SaaS products.

My work started with traditional automation frameworks, API testing, CI/CD pipelines, and distributed systems. Over the past few years that naturally evolved into a different challenge:

> **How do you build confidence in software that doesn't produce the same answer twice?**

That question led me into AI Quality Engineering.

Today I'm building practical frameworks for evaluating LLMs, AI agents, RAG systems, Voice AI, and AI-powered applications using the same engineering discipline I've applied to enterprise software throughout my career.

---

# Start Here

**[agent-evaluation-platform](https://github.com/guruambati/agent-evaluation-platform)**: eval-driven development for an AI agent that triages malware detonation reports.
Golden dataset, trajectory and tool-use scoring, grounding checks that catch hallucinated IOCs, an LLM judge calibrated against human labels, and a CI gate that blocks any prompt, model or tool change that regresses. Production misses become permanent eval cases.

**[llm-performance-lab](https://github.com/guruambati/llm-performance-lab)**: load tests for that agent service with Locust and k6, latency and error budgets enforced in CI, client vs server p95 cross-checked against Prometheus, and a Grafana dashboard with SLO alerts.

---

# What I'm Working On

I'm building production-inspired AI quality engineering frameworks around:

- LLM Evaluation
- AI Agent Testing
- RAG Validation
- Voice AI Quality
- Healthcare AI Safety
- Prompt Injection Security
- AI Infrastructure Validation
- Conversational AI
- AI Observability
- Performance & Reliability
- Test Infrastructure
- CI/CD Quality Gates

My goal isn't to build demos.

It's to build reusable engineering frameworks that help teams ship AI systems with confidence.

---

# AI Quality Engineering Architecture

```text
                    User / Voice / API Request
                               │
                               ▼
                     Prompt + Context Builder
                               │
                               ▼
                  LLM / Agent / RAG Application
                               │
         ┌──────────────┬───────────────┬─────────────┐
         │              │               │             │
         ▼              ▼               ▼             ▼
    Retrieval      Tool Calls       Memory       External APIs
         │              │               │             │
         └──────────────┴───────────────┴─────────────┘
                               │
                               ▼
                  AI Quality Evaluation Layer
                               │
     ┌────────────────────────────────────────────────────┐
     │ Faithfulness                                       │
     │ Hallucination Detection                            │
     │ Answer Relevance                                   │
     │ Context Precision                                  │
     │ Safety & Prompt Injection                          │
     │ Tool Call Validation                               │
     │ Latency & Performance                              │
     │ Cost & Token Usage                                 │
     │ Regression Stability                               │
     │ Observability & Tracing                            │
     └────────────────────────────────────────────────────┘
                               │
                               ▼
               GitHub Actions • CI/CD Quality Gates
                               │
                               ▼
                  Reports • Dashboards • Metrics
```

---

# Featured Projects

| Project | Focus |
|----------|-------|
| [Agent Evaluation Platform](https://github.com/guruambati/agent-evaluation-platform) | Eval-driven development for a security triage agent: golden datasets, trajectory and tool-use evals, judge calibration, CI eval gates, agent skill files |
| [LLM Performance Lab](https://github.com/guruambati/llm-performance-lab) | Locust and k6 load tests for an agent service, CI performance budgets, Prometheus and Grafana |
| [Agent Tool-Call Testing](https://github.com/guruambati/agent-tool-call-testing-framework) | Tool selection, argument validation, and planner behaviour for AI agents |
| [MCP Testing Framework](https://github.com/guruambati/mcp-testing-framework) | Model Context Protocol validation and tool integration testing |
| [LLM Regression Suite](https://github.com/guruambati/llm-regression-test-suite) | Golden-dataset regression testing for LLM output |
| [S3 Storage Automation](https://github.com/guruambati/s3-storage-automation) | Object storage tests: multipart, integrity, presigned URLs, concurrency |
| Voice AI Quality Lab | Automated evaluation of Voice AI agents including STT degradation, barge-in, latency, hallucination detection, escalation, and PII-safe summaries |
| Healthcare AI Quality | Medical AI safety, PHI protection, dosage validation, retrieval quality, grounded responses, and clinical risk evaluation |
| LLM Evaluation Framework | DeepEval and RAGAS based evaluation for faithfulness, relevance, hallucination detection, and regression testing |
| RAG Testing Framework | Retrieval precision, context quality, grounding, citation validation, and answer consistency |
| Prompt Injection Security | Jailbreak detection, adversarial prompts, prompt leakage, and safety validation |
| Playwright AI Test Suite | Browser automation for AI-powered web applications |
| AI API Contract Testing | Contract validation and schema verification for AI services |
| AI Infrastructure Validation | Infrastructure quality, deployment validation, resilience, and production readiness |
| AI Chaos Engineering Lab | Failure injection, resiliency testing, and recovery validation |

Additional repositories cover observability, regression testing, synthetic data generation, model validation, browser agents, cloud automation, storage systems, and developer tooling.

---

# How I Think About AI Quality

Traditional software testing asks a simple question:

> **Did the application produce the expected output?**

AI systems are different.

The same prompt may generate different responses while still being correct.

Instead of exact string matching, I evaluate systems using measurable quality dimensions such as:

- Faithfulness
- Hallucination Detection
- Relevance
- Context Quality
- Safety
- Prompt Injection Resistance
- Tool Call Accuracy
- Reliability
- Latency
- Cost
- Regression Stability

The goal isn't deterministic output.

The goal is deterministic quality.

---

# Enterprise Background

Everything I build for AI is grounded in enterprise engineering experience.

## Banking & Payments

- LoanIQ
- nCino
- ISO 20022
- SWIFT MT/MX
- ACH
- Fedwire
- AML / KYC
- Fircosoft
- Kafka
- SQL Reconciliation
- GraphQL Contract Validation

## Cloud Security

- FortiAnalyzer Cloud
- FortiGate Cloud
- FortiToken Cloud
- FortiSASE
- OAuth
- MFA
- Distributed Telemetry
- Log Analytics
- Identity Services

## Test Infrastructure

- Python
- PyTest
- Playwright
- Selenium
- GitHub Actions
- Jenkins
- Docker
- Kubernetes
- AWS
- Azure
- CI/CD Quality Gates

---

# Technologies

### Languages

Python • TypeScript • JavaScript • Java • SQL

### AI

DeepEval • RAGAS • Claude • Claude Code • Agent Skills • Ollama • MCP • LLM-as-a-Judge • Judge Calibration • Eval-Driven Development

### Automation

PyTest • Playwright • Selenium • REST Assured • Postman • GraphQL • API Testing • Locust • k6 • JMeter

### Observability

Prometheus • Grafana • GitHub Actions • Jenkins • Docker

---

# Current Focus

I'm currently exploring:

- Multi-Agent Systems
- AI Reliability Engineering
- Voice AI Evaluation
- Healthcare AI Safety
- AI Observability
- AI Platform Testing

---

# Connect

**guruambati11@gmail.com**

 **https://linkedin.com/in/guruamb**

 **https://github.com/guruambati**

---

> *"Quality isn't proving software works once. It's building enough evidence that engineers trust it every time."*
