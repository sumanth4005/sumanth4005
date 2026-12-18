# Sumanth Manthena
**AI engineer. I build LLM systems that are tested before they ship: agents, RAG, evals and cost-aware routing.**

PhD student (Computer & Information Systems) · M.S. Information Science (4.0 GPA) · 3+ years as a software engineer

**Open to Summer 2027 AI/ML engineering internships and part-time applied-AI roles** · [LinkedIn](https://linkedin.com/in/sumanth-manthena) · [Email](mailto:sumanthrdy4005@gmail.com)

---

### Flagship projects
Each one has an eval set, tests that run in CI, and a README that opens with real results.

| Project | The problem | What I measured |
|---|---|---|
| [**Text-to-SQL Analytics Agent**](https://github.com/sumanth4005/text-to-sql-analytics-agent) | Plain-English questions to a database, without letting an LLM change or leak data. 4 safety layers, self-correcting retries | 24/24 execution accuracy · 4/4 unsafe requests stopped |
| [**LLM Eval & Regression Dashboard**](https://github.com/sumanth4005/llm-eval-regression-dashboard) | Model or prompt updates that look fine on average but break something critical | Fails a release with the same 80% pass rate that leaks PII · McNemar test · record/replay |
| [**Multi-Tenant RAG SaaS**](https://github.com/sumanth4005/multi-tenant-rag-saas) | One RAG API for many customers, with no customer ever seeing another's data | 0 leaks in 72 attack probes · 0 wrong answers · FastAPI, hashed keys, quotas |

### More work
- [**Tool-calling agent with guardrails**](https://github.com/sumanth4005/tool-calling-agent-guardrails): 100% task success vs 33% for a naive agent when 30% of model outputs are bad
- [**BankBuddy: RAG banking chatbot**](https://github.com/sumanth4005/bankbuddy-chatbot) ([live demo](https://bankbuddy-chatbot.streamlit.app)): 83% top-1 / 97% top-3 retrieval on unseen questions, PII blocking, human handoff
- [**LLM observability & monitoring**](https://github.com/sumanth4005/llm-observability-monitoring): latency, token, cost and quality traces with a version-vs-version gate
- [**RAG hybrid retrieval & reranking**](https://github.com/sumanth4005/rag-hybrid-retrieval-reranking): BM25 vs dense vs hybrid (RRF); 90.9% recall@1 on 44 questions
- [**Demand forecasting & anomaly detection**](https://github.com/sumanth4005/demand-forecasting-anomaly-detection): 15% lower RMSE than a seasonal baseline, drift check

### How I work
- **Measure first.** No claim without an eval set I can rerun, and I report held-out results even when they're worse.
- **Fail safe.** Refusing beats guessing, and safety problems block a release even when averages look fine.
- **Keep it shippable.** Small, readable code, pinned dependencies, CI on every push.

### Tech stack
- **LLMs & agents:** RAG, tool calling, structured outputs, guardrails, OpenAI / Gemini APIs
- **Evaluation:** eval-set design, execution accuracy, hit@k / MRR, groundedness and PII checks, paired significance tests, release gates
- **Backend & data:** Python, FastAPI, SQL, SQLite, REST APIs, pandas, scikit-learn, pytest, GitHub Actions

### Education
Ph.D. Computer & Information Systems, Wayland Baptist University (2026–2030) · M.S. Information Science, Trine University (4.0) · B.Tech CS, JNTU Hyderabad

<sub>All projects here are portfolio projects. They run offline by default, and every number can be reproduced from the repo's own eval script.</sub>
