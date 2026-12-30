# Hi, I’m Prasanth Pandiselvan

**Applied AI Engineer | Agentic Systems, LLM Engineering & AI Automation**

I build AI assistants, Python services and automated workflows. My 9+ years in enterprise IT and operations include leading engineering teams, mentoring engineers and restoring production services when things go wrong.

Berlin, Germany · Available immediately · Open to relocation across Germany and remote work from Germany

[Portfolio](https://prasanthp01.github.io/) · [Download CV](https://prasanthp01.github.io/cv/Prasanth_Pandiselvan_Applied_AI_Engineer_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/prasanth-pandiselvan/)

## Selected independent projects

### RouteBench | Local-first AI engineering platform and R&D

I’m building RouteBench to test how inference settings affect the correctness and speed of generated code.

- **Prototype** — I built a Python coding agent with automated code verification. It runs Qwen3.5-4B on a 24 GB M4 MacBook Air with Apple MLX, streams responses over gRPC and records results in SQLite.
- **Experiment** — On one duplicate-detection task, keeping the model loaded reduced median request-to-verification time from **6.34 s to 1.74 s**. All 5 cold and 20 warm runs passed.
- **Planned** — Use benchmark results to select a model for each coding task.

### Gappa Zappa | Production point-of-sale system

I built and maintained a FastAPI and React application that processed 250+ orders at one store. I cut startup calls from 12 to one and replaced about 70 inventory queries with one grouped SQL query. After disk exhaustion took PostgreSQL offline, I freed about 9 GB to restore service and added preventive checks. The Docker deployment workflow uses GitHub Actions to test migrations, check for active sales and run smoke tests.

### Trippy | Multi-agent travel planner

I coordinated parallel travel research with LangGraph and MCP, used PostgreSQL checkpoints and worker leases for recovery, and traced retries and latency in LangSmith. I created 30 synthetic conversations covering 45 turns.

### PI-Lens | Multilingual product assistant

I used deterministic matching for 890 products and Claude for wording. All 104 decision tests passed. A source check blocked eight unsupported replies.

## Engineering experience

- **maxQ** — I led architecture and owned deployments for four products in a four-person team. I worked with a healthcare client’s quality team to automate German documentation for 57 Jira rules using n8n and Claude Haiku on Amazon Bedrock. JavaScript enforced structure and scored drafts. Only scores above 95/100 qualified for publication. Ten failed attempts triggered human review. I also designed tenant isolation, access controls, model routing and audit logs for maxQ One.
- **TabakTempel · Volunteer** — I used Python and GPT-4 to generate 200–300 product descriptions per batch with automated checks and human review before publication. A FastAPI and PostgreSQL workflow cut processing time for deliveries of 500+ items from 1.5 days to about 20 minutes.
- **Enphase** — I led development of a Teams assistant, built the Python bot and integrated my team’s retrieval service. We piloted it with 10 agents before rollout across a support organisation of 800+. I led three systems engineers and managed daily operations for 50 field engineers.
- **Infosys** — I automated routine IBM AS/400 alerts using Python and SikuliX and escalated higher-risk cases to operators.

## Other public repositories

- [KnowledgeOps](https://github.com/prasanthp01/knowledgeops) · Permission checks and BM25 retrieval
- [FlowOps](https://github.com/prasanthp01/flowops) · Approval workflows with PostgreSQL
- [AgentOps](https://github.com/prasanthp01/agentops) · Model routing with budget controls
- [Secret Finder](https://github.com/prasanthp01/secret-finder) · Python CLI for detecting secrets in Git repositories

KnowledgeOps, FlowOps and AgentOps used synthetic data and mock providers with live model calls disabled. Their hosted demos have been retired.
