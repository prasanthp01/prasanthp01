# Hi, I’m Prasanth Pandiselvan

**Senior Applied AI Engineer | AI Architecture, Agentic Systems & LLM Evaluation**

I design AI systems, build the Python services behind them and test how agents recover when tools fail or jobs are interrupted. My 9+ years span enterprise IT, renewable energy and AI startups.

Berlin, Germany · Available immediately for on-site, hybrid and remote work

[Portfolio](https://prasanthp01.github.io/) · [Download CV](https://prasanthp01.github.io/cv/Prasanth_Pandiselvan_Senior_Applied_AI_Engineer.pdf) · [LinkedIn](https://www.linkedin.com/in/prasanth-pandiselvan/)

## Engineering experience

- **maxQ** — I owned architecture and deployment for four products in a four-person team. I automated German documentation for 57 Jira rules using n8n and Claude on Amazon Bedrock. Only drafts scoring above 95/100 were published. I also designed the architecture for maxQ One, including tenant isolation, role-based access, audit logs and model fallback.
- **TabakTempel · Volunteer** — I connected FastAPI and PostgreSQL to Shopware, cutting processing time for deliveries of 500+ items from 1.5 days to 20 minutes.
- **Enphase** — I led daily operations for 50 field engineers. I built the Python bot for a Teams assistant and ran a pilot with 10 agents in a support organisation of 800+.

## [RouteBench | Local-first coding agent and model routing](https://prasanthp01.github.io/#routebench)

Independent project · December 2026 to present

- **Implemented** — An isolated Qwen3.5-4B BF16 worker on Apple MLX, asynchronous gRPC streaming, a restricted Python evaluator and SQLite storage that prevents duplicate records. I compared quality using paired tests and session-level bootstrap estimates, and tested failover with demo adapters.
- **Measured** — On one duplicate-detection task on an M4 Mac, median time from request to verification was **6.34 seconds cold and 1.74 seconds with the model already loaded**. All 5 cold and 20 warm runs passed.
- **In progress** — I’m building repeatable benchmarks to compare models on the same coding tasks.
- **Planned** — Use benchmark results to choose a model for each coding task.

## More independent projects

| Project | What I built and tested |
| --- | --- |
| **Trippy** | Coordinated travel research with LangGraph and MCP. Used PostgreSQL checkpoints for recovery, traced retries in LangSmith and created 30 synthetic conversations covering 45 turns. |
| **PI-Lens** | Matched 890 products using rules and limited Claude to phrasing replies. All 104 decision cases passed. A source check blocked eight unsupported replies. |
| **Gappa Zappa** | Processed 254 orders at one store in August and September 2026. Used IndexedDB for offline orders, unique request IDs to prevent duplicate sales and PostgreSQL row locks for stock updates. I traced an outage to 178 test databases left on disk and added automatic cleanup and disk space checks before deployment. |
| [**KnowledgeOps**](https://github.com/prasanthp01/knowledgeops) | Checked permissions before BM25 ranking. In a 30-case synthetic evaluation, Recall@3 reached 100% on 22 answerable queries and all nine abstention checks passed. |

[Projects](https://prasanthp01.github.io/#projects) · [Experience](https://prasanthp01.github.io/#experience) · [Skills and training](https://prasanthp01.github.io/#skills)

## Other public repositories

- [FlowOps](https://github.com/prasanthp01/flowops) · Approval workflows with PostgreSQL
- [AgentOps](https://github.com/prasanthp01/agentops) · Model routing with budget controls
- [Secret Finder](https://github.com/prasanthp01/secret-finder) · Python CLI for detecting secrets in Git repositories

KnowledgeOps, FlowOps and AgentOps used synthetic data and mock providers with live model calls disabled. Their hosted demos have been retired.
