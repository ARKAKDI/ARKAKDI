# Maxim Zheliba

AI automation engineer. I build LLM tools for customer support and QA teams:
support agents with retrieval over a help center, evals that decide which model
to run, and automation that turns messy tickets into something a developer can act on.

What I have built at work:

- a support AI agent on the LiveChat / HelpDesk APIs with RAG over the knowledge base and LLMs through OpenRouter;
- weekly evals on failed chats to pick the model with the best quality for the price;
- a Python triage tool that matches new tickets to known bugs;
- a Playwright tool that reproduces a reported bug and drafts the bug report;
- churn automation in n8n and PagerDuty alerts with handover to a human;
- Claude Code in daily work, including in GitHub Actions CI.

## Public projects

These are rebuilt from scratch on synthetic data to show the approach:

| Project | What it does |
|---|---|
| [support-bot-evals](https://github.com/ARKAKDI/support-bot-evals) | Evals for a RAG support bot: 24 hard chats, rule-based graders, quality and cost per model, weekly run in GitHub Actions |
| [bug-repro-agent](https://github.com/ARKAKDI/bug-repro-agent) | Reproduces bug reports in Chromium with Playwright and drafts the bug report; an LLM turns free text into executable steps |
| [ticket-triage](https://github.com/ARKAKDI/ticket-triage) | Matches tickets to known bugs with TF-IDF, sends borderline cases to review or an LLM check, measured on labelled tickets |
| [support-kb-rag](https://github.com/ARKAKDI/support-kb-rag) | Retrieval for a support knowledge base: BM25, embeddings and hybrid search, reranking, recall@k / MRR / nDCG on labelled questions |
| [support-agent-graph](https://github.com/ARKAKDI/support-agent-graph) | Multi-agent LangGraph pipeline for tickets: planner, parallel workers, judge with revisions, retries, timeouts and handover to a human |
| [goal-browser-agent](https://github.com/ARKAKDI/goal-browser-agent) | Browser agent on Playwright: goal, navigate, done; guardrails for risky buttons and task evals with independent checks |

**Stack:** Python, LangGraph, Playwright, OpenRouter, RAG, embeddings, evals, GitHub Actions, n8n, REST APIs.
