# Hi, I'm Sumanth Manthena

Software engineer and PhD student in Computer and Information Systems with an M.S. in Information Systems (4.0 GPA). I build, evaluate and document practical AI and data applications in Python, taking them from prototype to something people can rely on: grounded answers, safety guardrails, human handoff and measured results.

## Experience
- **Software Engineer, Profile DM Inc** (May 2024 – Aug 2026): Python/SQL workflows, ETL pipelines and REST API integrations for a financial services client; data validation, testing and CI/CD release support.
- **Software Engineer, Deloitte** (May 2021 – May 2022, India): enterprise application enhancements, SQL, integrations, testing and technical documentation for client projects.

## Projects

| Project | What it shows | Stack |
|---|---|---|
| [RAG hybrid retrieval & reranking](https://github.com/sumanth4005/rag-hybrid-retrieval-reranking) | Chunking strategies, BM25 vs dense vs hybrid (RRF), reranking and cited JSON answers; best setup 90.9% recall@1, MRR 0.94 on 44 questions | Python, scikit-learn, rank-bm25 |
| [Tool-calling agent with guardrails](https://github.com/sumanth4005/tool-calling-agent-guardrails) | Function calling with output validation, tool retries, model fallback and tracing; task success held at 100% vs 33% naive under 30% bad model outputs | Python |
| [LLM observability & monitoring](https://github.com/sumanth4005/llm-observability-monitoring) | Traces latency, tokens, cost, errors and quality to SQLite; dashboard and release gate comparing prompt/model versions | Python, SQLite, pandas |
| [BankBuddy: RAG banking chatbot](https://github.com/sumanth4005/bankbuddy-chatbot) · [live demo](https://bankbuddy-chatbot.streamlit.app) | Answers only from retrieved FAQs; PII blocking and human handoff. 83% top-1 / 97% top-3 retrieval on unseen questions; ~5x faster with a lighter LLM | Python, sentence-transformers, Gemini API, Streamlit |
| [LLM eval harness](https://github.com/sumanth4005/llm-eval-harness) | Go/no-go release gate: correctness, groundedness, PII leaks, refusals. v1 NO-GO, v2 GO (100% grounded, 0 PII leaks) | Python (standard library), unittest |
| [RAG retrieval evaluation](https://github.com/sumanth4005/rag-retrieval-eval) | TF-IDF, BM25 and hybrid retrievers from scratch; BM25 93.3% hit@3, MRR 0.849, with error analysis | Python, NumPy |
| [Demand forecasting & anomaly detection](https://github.com/sumanth4005/demand-forecasting-anomaly-detection) | Leak-free features, 15% lower RMSE than a seasonal baseline, 2/2 injected anomalies caught, drift check | Python, pandas, scikit-learn |
| [AI customer review intelligence](https://github.com/sumanth4005/AI-Customer-Review-Intelligence) | 37,427 Google Play reviews: 36% negative for games vs 22% overall, turned into prioritized user stories | Python, pandas, matplotlib |

## What I work with
- **AI and LLMs:** RAG, semantic search, TF-IDF / BM25 retrieval, Gemini API, prompt design, guardrails (PII blocking, human handoff)
- **Evaluation:** test-set design, accuracy / F1, hit@k and MRR, groundedness and hallucination checks, release gates
- **Data and ML:** Python, SQL, pandas, NumPy, scikit-learn, matplotlib, forecasting, anomaly detection, drift checks
- **Engineering:** ETL pipelines, REST APIs, unit and integration testing, CI/CD, Git and GitHub, Streamlit

## Education
- Ph.D. in Computer and Information Systems, Wayland Baptist University (2026–2030, expected)
- M.S. in Information Systems, Trine University (GPA 4.0, 2024)
- B.Tech in Computer Science, JNTU Hyderabad (2021)

📫 [LinkedIn](https://linkedin.com/in/sumanth-manthena) · sumanthrdy4005@gmail.com
