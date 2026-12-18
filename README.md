# Sumanth Manthena
**I build LLM systems that are measured before they ship: agents, RAG, evals and cost-aware routing.**
PhD student (Computer & Information Systems) · M.S. Information Science (4.0) · 3+ years as a software engineer

[LinkedIn](https://linkedin.com/in/sumanth-manthena) · [Email](mailto:sumanthrdy4005@gmail.com) · **Open to Summer 2027 AI/ML engineering internships and part-time applied-AI roles**

---

### What I build
- **Reliable:** every project ships with an eval set, tests and CI. If a change makes it worse, the build says so.
- **Safe by design:** read-only SQL behind layered guards, PII blocking, cited answers or an honest refusal.
- **Cost and latency aware:** traced tokens, cost and p95 latency, and release gates that compare versions.

### Featured projects
| Project | What it does | Result |
|---|---|---|
| [**Text-to-SQL Analytics Agent**](https://github.com/sumanth4005/text-to-sql-analytics-agent) | Plain-English questions → safe read-only SQL → answer + chart. 4 safety layers, self-correction | 24/24 execution accuracy · 4/4 unsafe requests handled · CI green |
| [**LLM Eval & Regression Dashboard**](https://github.com/sumanth4005/llm-eval-regression-dashboard) | Release gate for LLM apps: paired comparison, McNemar test, PII/refusal graders, record/replay, HTML report | Catches 2 safety regressions that a flat 80% pass rate hides · CI green |
| [**Multi-Tenant RAG SaaS**](https://github.com/sumanth4005/multi-tenant-rag-saas) | FastAPI RAG service for many customers: hashed API keys, rate limits, quotas, cited answers or refusal | 0 leaks in 72 cross-tenant attack probes · 0 wrong answers · CI green |
| [**Tool-calling agent with guardrails**](https://github.com/sumanth4005/tool-calling-agent-guardrails) | Output validation, retries, model fallback, tracing | 100% task success vs 33% naive under 30% bad outputs |
| [**LLM observability & monitoring**](https://github.com/sumanth4005/llm-observability-monitoring) | Latency, tokens, cost and quality traces + release gate | Version-vs-version regression gate |
| [**BankBuddy: RAG banking chatbot**](https://github.com/sumanth4005/bankbuddy-chatbot) · [live demo](https://bankbuddy-chatbot.streamlit.app) | Answers only from retrieved FAQs; PII blocking, human handoff | 83% top-1 / 97% top-3 retrieval on unseen questions |

<sub>Portfolio projects: each one runs offline by default, and every number can be reproduced from the repo's own eval script.</sub>

### Tech stack
- **LLMs & agents:** RAG, tool calling, structured outputs, guardrails, OpenAI / Gemini APIs
- **Evaluation:** eval-set design, execution accuracy, hit@k / MRR, groundedness checks, release gates
- **Backend & data:** Python, SQL, SQLite, FastAPI, REST APIs, pandas, scikit-learn, pytest, GitHub Actions

### Education
Ph.D. Computer & Information Systems, Wayland Baptist University (2026–2030) · M.S. Information Science, Trine University (4.0) · B.Tech CS, JNTU Hyderabad
