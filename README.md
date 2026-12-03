
<div align="center">

<img src="https://raw.githubusercontent.com/soham04mehra/soham04mehra/main/assets/hero-obsidian.svg" width="100%" alt="Soham Mehra — AI Systems, Generative AI and RAG"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/soham-mehra-b5360a375/)
[![Medium](https://img.shields.io/badge/Medium-Read%20Articles-12100E?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@sohammehra04)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/soham04mehra)
[![Udemy](https://img.shields.io/badge/Udemy-Certification-A435F0?style=flat-square&logo=udemy&logoColor=white)](https://www.udemy.com/certificate/UC-c31d3e33-d0e5-4b66-af99-061ef8241433/)

</div>

---

## / 01 — ABOUT

I'm **Soham Mehra**, a Computer Science student specializing in AI & ML, interested in building reliable AI systems.

My focus is on the engineering behind intelligent applications: how information is retrieved, how agents make decisions, how systems are evaluated, and how failures can be identified and corrected.

I enjoy working across the AI engineering lifecycle — from experimentation and retrieval design to backend development and deployment.

```text
CURRENT INTERESTS

01 / Retrieval systems       — Hybrid search, ranking, context
02 / Agentic systems         — Workflows, orchestration, tools
03 / AI evaluation           — Testing, metrics, failure analysis
04 / System reliability      — Debugging, observability, guardrails
```

---

## / 02 — TECHNICAL STACK

<div align="center">

**LANGUAGES**

<img src="https://skillicons.dev/icons?i=python,cpp,java&theme=dark" />

<br/><br/>

**AI / MACHINE LEARNING**

<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/RAG-4F46E5?style=flat-square"/>
<img src="https://img.shields.io/badge/RAGAS-6C5CE7?style=flat-square"/>
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
<img src="https://img.shields.io/badge/Embeddings-0891B2?style=flat-square"/>
<img src="https://img.shields.io/badge/BM25-334155?style=flat-square"/>
<img src="https://img.shields.io/badge/Hybrid_Search-0E7490?style=flat-square"/>

<br/><br/>

**BACKEND & DATA**

<img src="https://skillicons.dev/icons?i=fastapi,postgres,supabase,redis,docker&theme=dark" />

<br/><br/>

**MODELS & PLATFORMS**

<img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square"/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>

</div>

---

## / 03 — SELECTED PROJECTS

### 01. Agentic SRE

**AI-assisted incident investigation and system diagnosis**

An agentic workflow designed to investigate infrastructure incidents, understand symptoms, plan diagnostic actions, observe results, and generate reports.

**Architecture**

```text
UNDERSTAND
    ↓
PLAN
    ↓
EXECUTE
    ↓
OBSERVE
    ↓
EVALUATE
    ↓
REPORT
```

- Built using LangGraph with a six-stage workflow.
- Explores scenarios such as database connection exhaustion, bad deployments, memory leaks, and downstream timeouts.
- Uses Supabase for storing investigation summaries and embeddings.
- Focuses on structured diagnosis rather than blind automated remediation.

**Technologies:** Python · LangGraph · Supabase · LLMs

[Live Project ↗](https://agentic-sre.vercel.app/)

---

### 02. Clinical Trial Navigator

**Hybrid retrieval and evaluation for clinical trial discovery**

A retrieval system designed to improve the discovery of relevant clinical trials using structured document processing and hybrid search.

- Processes clinical trial information from ClinicalTrials.gov.
- Uses five-section chunking for document organization.
- Combines dense retrieval and PostgreSQL full-text search.
- Implements Reciprocal Rank Fusion (RRF) to combine retrieval results.
- Evaluates retrieval quality using Precision@5, MRR, and NDCG.

**Evaluation snapshot**

| Metric | Result |
|:--|--:|
| Precision@5 | 1.000 |
| MRR | 1.000 |
| NDCG | 1.000 |
| Evaluation corpus | 250 chunks |

Dense-only retrieval missed 72.3% of the relevant results identified in the comparison evaluation, motivating the hybrid retrieval approach.

**Technologies:** Python · PostgreSQL · pgvector · BM25 · RRF · FastEmbed

---

### 03. Multi-Restaurant RAG Chatbot

**Conversational ordering and restaurant intelligence**

A restaurant-focused application combining conversational AI with restaurant operations and QR-based ordering.

- Developed the AI chatbot and retrieval functionality.
- Uses PostgreSQL with pgvector and full-text search.
- Integrates Groq-hosted LLMs with Gemini fallback.
- Uses Redis for caching.
- Supports menu queries, ordering workflows, and allergy-related questions.

**Technologies:** Python · RAG · PostgreSQL · pgvector · Redis · Groq · Gemini

[Live Project ↗](https://restaurant-cb-os.vercel.app/)

---

## / 04 — WHAT I'M EXPLORING

<details>
<summary><b>01 / Retrieval Engineering</b></summary>

- Dense and sparse retrieval
- Hybrid search architectures
- Embedding models and similarity search
- Reciprocal Rank Fusion
- Reranking and retrieval evaluation
- Context construction and chunking strategies

</details>

<details>
<summary><b>02 / Agentic AI</b></summary>

- LangGraph workflows
- Tool calling and structured outputs
- State management
- Agent execution and control flow
- Failure handling and workflow evaluation

</details>

<details>
<summary><b>03 / AI Reliability & Evaluation</b></summary>

- RAG evaluation with RAGAS
- Retrieval quality metrics
- Hallucination analysis
- Guardrails and validation
- Debugging and failure analysis
- Testing AI workflows

</details>

<details>
<summary><b>04 / AI Infrastructure</b></summary>

- FastAPI backend development
- PostgreSQL and vector databases
- Redis and caching
- Docker and containerization
- AWS fundamentals
- CI/CD and deployment workflows

</details>

---

## / 05 — BEYOND THE CODE

I also enjoy exploring ideas around technology, engineering, and how complex systems behave.

I occasionally write about what I learn, the problems I encounter, and the engineering decisions behind my projects.

<div align="center">

[**Read my writing on Medium ↗**](https://medium.com/@sohammehra04)

<br/>

<sub>BUILD · QUESTION · EVALUATE · IMPROVE</sub>

</div>

---

<div align="center">

### Building AI systems that get better with scrutiny.

<sub>SOHAM MEHRA · AI / ML · GENERATIVE AI</sub>

</div>
