# Hi, I'm Prasanth Pandiselvan

**AI Engineer | Agentic AI and AI Automation**  
Berlin, Germany · 9+ years · Available immediately  
**Portfolio:** [prasanthp01.github.io](https://prasanthp01.github.io/)

> Automate work. Build AI agents. Production LLM agents and automations, built with evaluations, approvals and audit trails, designed with EU AI Act controls in mind.

AI Engineer with 9+ years across enterprise IT, renewable energy and AI startups. Turns manual business processes into production LLM agents and automations for healthcare, energy and ecommerce teams. Builds agent harnesses with typed tools, review gates, evals and tracing, uses an LLM only where rules fall short, and designs with EU AI Act controls in mind. Led a 50-engineer Tier 3 team at Enphase.

[Portfolio](https://prasanthp01.github.io) · [Download CV](https://prasanthp01.github.io/cv/Prasanth-Pandiselvan-AI-Engineer-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/prasanth-pandiselvan) · [Email](mailto:prasanth.pandiselvam@gmail.com)

## Results

* **170+ runs** a month of a healthcare client's LLM workflow, with 110+ hours saved
* **160+ hours** a week saved (estimate) by a Teams LLM assistant for 800+ agents and 2,400+ queries a day
* **5,000+ endpoints** automated across 190 sites for a US retailer, with 40% less manual IT work
* **1.5 days to 20 min** per supplier delivery for a 2,000+ product shop
* **40%** lower MTTR across 1,500+ Tier 3 incidents

## Projects

* **FirstCause**: Incident investigation agent with tool calling, audit records and human approval.  
  Python, LangGraph, MCP · Private repository
* **AegisFin**: Building a self-hosted AML alert triage agent for EU fintechs with PII tokenisation, approval gates, an append-only audit trail and red team evaluations.  
  Python, MCP, Ollama, Docker · In development
* **Trippy**: Multi-agent travel planner with adviser, research and composer agents and code-validated outputs. 205 automated tests with evaluation gates. 120 of 120 runs passed at 24 parallel users, about 9 cents per plan.  
  LangGraph, FastAPI, PostgreSQL · Private repository
* **ClosedLoop**: Turns messy Excel requests into validated Jira work items. BPMN process models and C4 architecture.  
  Python, FastAPI, Jira API, BPMN, C4 · Private repository
* **PI-Lens**: Multilingual product assistant built as an LLM harness. Tested code picks the product and Claude Haiku only phrases the reply, with Sonnet fallback and a template guard. 507 automated tests, 99.9% typo-match accuracy and about 28 ms per request across 890 products in four languages.  
  n8n, Claude, React, TypeScript · Private repository
* **Gappa Zappa**: POS and QR ordering app with multi-tenant isolation, in real use at a family food truck since July 2026. 63 automated tests.  
  FastAPI, PostgreSQL, PWA · Private repository

### Earlier independent work

* [**Secret Finder**](https://github.com/prasanthp01/secret-finder): Python CLI that detects secrets in Git repositories.
* [**KnowledgeOps**](https://github.com/prasanthp01/knowledgeops): Permission aware policy search with citations, built to test how far BM25 retrieval can be trusted.
* [**FlowOps**](https://github.com/prasanthp01/flowops): PostgreSQL backed order escalation workflow.
* [**AgentOps**](https://github.com/prasanthp01/agentops): Model router with budget controls.

KnowledgeOps, FlowOps and AgentOps used synthetic data and mock providers with live model calls disabled. Their hosted demos have been retired. These tests do not establish real production deployment, live LLM quality or commercial scale.

## Experience

**Agentic AI Engineer (Independent)**  
Independent open source projects · Berlin, Germany · Nov 2026 to present

* **FirstCause:** Built an incident investigation agent with tool calling, audit records and human approval.
* **AegisFin:** Building a self-hosted AML alert triage agent for EU fintechs with PII tokenisation, approval gates, an append-only audit trail and red team evaluations.

**AI Automation Engineer**  
maxQ.solutions GmbH · AI product startup · Freiburg, Germany (Remote) · May 2026 to Oct 2026

* **Product ownership:** Owned the roadmap and delivery of four AI products and took the Social Media Manager SaaS to beta with external users.
* **Healthcare client:** Built an n8n and Amazon Bedrock (Claude) workflow that documents 57 Jira automation rules in German Confluence, approved by the client's QM team and still running 170+ times a month.
* **Platform architecture:** Designed maxQ One, a multi-tenant AI workspace with RBAC, BYOK, approvals, audit logging and model fallback, gated by 437 automated tests.
* **Agent harness:** Built a LangGraph harness for delivery agents with Pydantic schemas and review gates.
* **Data automation:** Built Playwright scrapers for 2,481 German funding programmes and six GCC countries.

**DevOps and IT Integration Engineer (Volunteer)**  
TabakTempel GmbH · Ecommerce · Freiburg, Germany · May 2025 to Mar 2026

* **Approval app:** Built a supplier upload and approval app (FastAPI, PostgreSQL, Shopware API) that updates stock only after approval, cutting each weekly 500+ item delivery from 1.5 days to 20 minutes.
* **Back office automation:** Automated SKU and EAN matching, a shared stock pool for single, carton and combo products, reorder views and order updates, with Docker and CI/CD.

**Subject Matter Expert (Tier 3), Cloud and Infrastructure**  
Enphase Energy · Solar energy technology · Bengaluru, India · Jan 2022 to Apr 2025

* **Team leadership:** Led 50 US field engineers for 2.5 years, covering rosters, reviews, KPIs and SLAs.
* **LLM support assistant:** Built a Teams LLM assistant (Python, Azure, OpenAI) for 800+ support agents and 2,400+ queries a day. It resolved 60% of in-scope queries, saving an estimated 160+ agent hours and 20+ engineering hours a week.
* **Incident ownership:** Owned 1,500+ Tier 3 incidents in Salesforce and Jira and cut MTTR by 40%.
* **Customer delivery:** Handled solar installer escalations, trained engineers and briefed management.
* **Release safety:** Fixed a production incident where a firmware patch reversed CT readings in live customer systems, then added a gate that checks updates before release.

**Technology Analyst, Cloud and Infrastructure Automation**  
Infosys Ltd · IT services · Trivandrum, India · Dec 2016 to Jan 2022

* **Enterprise automation:** Delivered Azure migrations and automation with SCCM, SCOM and Azure AD across 190 locations and 5,000+ endpoints for a US retailer, cutting manual IT work by 40%.
* **RPA monitoring:** Built a Python and SikuliX bot for low-risk IBM AS/400 alerts, supporting 99.9% uptime.

## Skills

* **Agentic AI and LLMs:** LangGraph, LangChain, multi-agent systems, MCP servers and clients, tool calling, structured outputs, RAG, pgvector, prompt and context engineering, OpenAI API, Claude, Amazon Bedrock
* **Agent Harness:** Pydantic tool contracts, state checkpoints, loop control, retries, review gates, idempotency
* **Evals and Observability:** LLM-as-judge, regression and red-team evals, LangSmith, Grafana
* **AI Governance and Security:** EU AI Act, GDPR, guardrails, PII tokenisation, human-in-the-loop, audit trails
* **LLM Inference:** Ollama, vLLM, open-weight models, model routing, cost and latency tuning
* **Automation and Integration:** n8n, Power Automate, Copilot Studio, RPA (Python, SikuliX), REST APIs, webhooks, Playwright, ETL, BPMN 2.0, Jira, Confluence, Salesforce, ServiceNow, Shopware
* **Backend, Cloud and DevOps:** Python, FastAPI, Django, PostgreSQL, MySQL, pytest, TypeScript (working knowledge), Azure, Entra ID, RBAC, AWS, Docker, Linux, GitHub Actions CI/CD
* **Leadership and Delivery:** team leadership (50 engineers), customer and stakeholder delivery, training, roadmaps, C4 diagrams, Agile and Scrum, ITIL, Claude Code, Codex

## Education, courses, awards and languages

* B.E., Electronics and Instrumentation, Sri Ramakrishna Engineering College, India (2013 to 2016)
* Diploma, Electronics and Communication, Government Polytechnic College, India (2010 to 2013)
* AI Act Fundamentals (EU AI Act), Regulation AI (2026, exam score 93%): [verify AI-2026-D02B7CE8](https://www.regulation-ai.eu/en/verify/?id=AI-2026-D02B7CE8)
* Fast and Efficient LLM Inference with vLLM, DeepLearning.AI and Red Hat
* Agentic AI, DeepLearning.AI (2026)
* Agents in Microsoft Copilot Studio, Microsoft Learn (2026)
* Data Science using Python, Henry Harvin (2023)
* Best SME Award, Enphase (2025)
* Employee of the Month, Enphase (2024)
* Star Performer of the Quarter, Infosys (2019)
* Languages: English C2, full professional · German A1, actively improving · Tamil Native

Valid German work permit · Hybrid in Berlin or remote across Germany
