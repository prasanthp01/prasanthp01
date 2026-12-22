# Hi, I'm Prasanth Pandiselvan

**Senior Applied AI Engineer | Agentic AI, LLM Infrastructure & Evaluation**

I build Python services for AI agents and measure how model choices affect correctness, latency and cost. At maxQ, I owned architecture and deployment for four products in a four-person team. At Enphase, I led daily operations for 50 field engineers. My 9+ years span enterprise IT, renewable energy and AI startups.

Available immediately. On-site or hybrid in Berlin, remote within Germany.

[Portfolio](https://prasanthp01.github.io/) · [Download CV](https://prasanthp01.github.io/cv/Prasanth_Pandiselvan_Senior_Applied_AI_Engineer_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/prasanth-pandiselvan/)

## Current projects

### [RouteBench | Local-First AI Coding, Inference Benchmarking & Intelligent Model Routing](https://prasanthp01.github.io/#routebench)

Personal project · December 2026 to present

- **Implemented.** I built a local Qwen3.5 4B BF16 runtime on Apple MLX. A separate worker streams tokens over asynchronous gRPC. A restricted Python evaluator checks each solution, and SQLite stores results without duplicate writes. Earlier work covered paired quality tests, session-level bootstrap estimates and failover with demo adapters.
- **Measured.** On an Apple M4 with 24 GB of memory, one duplicate-detection task took 8.02 s cold and 1.79 s warm from request to verification. Both solutions passed all six checks. The 77.7% drop in latency describes one pair of runs on the same task.
- **In progress.** I’m extending model reuse beyond a single batch and building repeatable coding benchmarks. I tested a standalone Singleflight helper to share model loads. Integration with the worker is pending.
- **Planned.** I plan to compare quantization options, add coding-agent repair loops and use measured quality, latency and cost to select models.

### AegisFin

Design stage. I’m designing an agent to gather evidence and draft case files for anti-money-laundering reviews. The review rules reserve decisions for compliance officers.

## Public repositories

- [**KnowledgeOps**](https://github.com/prasanthp01/knowledgeops) · Filtered access before BM25 ranking. In a 30-case synthetic evaluation, KnowledgeOps achieved 100% Recall@3 on 22 queries with relevant passages and passed all nine abstention checks.
- [**FlowOps**](https://github.com/prasanthp01/flowops) · Order escalation workflow with PostgreSQL and human approvals.
- [**AgentOps**](https://github.com/prasanthp01/agentops) · Model router with budget controls.
- [**Secret Finder**](https://github.com/prasanthp01/secret-finder) · Python CLI that detects secrets in Git repositories.

KnowledgeOps, FlowOps and AgentOps used synthetic data and mock providers with live model calls disabled. Their hosted demos have been retired.

## Selected work

- **57 Jira rules** documented in German with n8n, Claude Haiku and Confluence.
- **1.5 days to 20 min** per delivery of 500+ items with a Shopware approval workflow.
- **10 agents** piloted the Teams assistant I built for a support team of 800+.

[More projects](https://prasanthp01.github.io/#projects) · [Experience](https://prasanthp01.github.io/#experience) · [Skills and training](https://prasanthp01.github.io/#skills)
