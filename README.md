![Raviteja Annam, Agentic AI Engineer and AI Architect. Agents act. Humans decide.](https://raw.githubusercontent.com/Raviteja-AI-architect/Ravitejas1596/ab39d5bdac8b5cee3488eb08d9497edd0a9b75e7/agents-act-humans-decide.png)

**AI Architect at Newbury Partners** · [Claude Certified Architect](https://www.credly.com/badges/3cb12b57-e6f1-402f-b8ce-4923907f40d4) · San Jose, CA · Open to U.S. relocation

I build agents that can wait for a human decision and search systems that cite the records behind an answer. At Newbury, I work on staffing operations and enterprise search. Before that, I built lending tools at Truist and real-time payment systems at Razorpay.

[Public projects](#project-gallery) · [Production work](#production-work) · [LinkedIn](https://www.linkedin.com/in/ravitejas1596) · [Email](mailto:ravitejas1596@gmail.com)

## Project gallery

| Agents & applications | Finance & risk |
| :--- | :--- |
| [![GlioblastomaGPT repository][gbm-art]][gbm]<br>After my father’s diagnosis, I built a research companion that searches PubMed and clinical trial records using LangGraph, BM25 and BGE-M3. [Code][gbm] · [Demo][gbm-demo] | [![FinSight repository][fin-art]][fin]<br>Ask a question about NVIDIA’s 10-K. FinSight retrieves and reranks filing passages with FAISS and flags weak evidence for human review. [Code][fin] |
| [![AgentPulse repository][pulse-art]][pulse]<br>Turns study notes into quizzes, schedules reviews with SM-2 spaced repetition and produces a weekly AI newsletter. [Code][pulse] · [Demo][pulse-demo] | [![Fraud Pattern Detector repository][fraud-art]][fraud]<br>Scores a transaction with XGBoost, shows which features drove the score and maps transactions that share identifiers. [Code][fraud] · [Demo][fraud-demo] |
| [![CineEnglish repository][cine-art]][cine]<br>Find a film at your English level, learn words from the subtitles and practice with a personalized quiz. [Code][cine] · [Demo][cine-demo] | [![Credit Risk Engine repository][credit-art]][credit]<br>Explore a borrower’s calibrated probability of default and use SHAP to see which attributes moved the score. [Code][credit] · [Demo][credit-demo] |

## Production work

### Newbury Partners · AI Architect

*Apr 2026 – present*

**StaffingAgent.ai** handles **27+ types of timesheet, pay and billing exceptions** in Bullhorn ATS. I built two LangGraph agents with durable execution. PostgreSQL checkpoints let a case wait for a human reply and resume by webhook after a worker restart. Agent guardrails restrict writes to an audited allowlist and require independent confirmation for sensitive changes.

**Newbury IQ** answers questions about meetings, emails and documents using only sources the user can access. I designed the permission-aware RAG pipeline, added query rewriting and corrective RAG, and evaluated retrieval changes before release. GraphRAG runs behind a feature flag.

![Newbury IQ retrieval pipeline: pgvector and PostgreSQL full-text search feed reciprocal rank fusion. Cohere reranks the results on Amazon Bedrock before the answer cites its sources.](https://raw.githubusercontent.com/Raviteja-AI-architect/Ravitejas1596/ab39d5bdac8b5cee3488eb08d9497edd0a9b75e7/newbury-iq-retrieval.png)

### Sheffield Financial, a division of Truist Bank · AI Engineer

*Jan 2025 – Apr 2026*

I built a LangGraph supervisor that managed context windows and delegated retrieval, risk assessment and response drafting to three agents. The supervisor–worker workflow cut query resolution time by **35%**. Our RAG pipeline made policy lookup **55% faster** across 10,000+ compliance documents. On 500+ reference questions evaluated with Ragas and LangSmith, faithfulness rose **12 points in eight weeks**.

### Razorpay · Senior Data & Machine Learning Engineer

*Feb 2019 – Jul 2023*

I helped design a Kafka and Flink platform that processed **500 million events a day** at under 200 ms latency. Adaptive payment routing recovered about **$4.8M in annual GMV**, and fraud detection reduced chargeback losses by about **$2.1M per year**.

### MUV Technologies Ltd · Cloud Support Engineer

*Jun 2017 – Jan 2019*

I automated operations for 50+ EC2 instances with Python and Bash and supported zero-downtime ERP and CRM migrations to AWS.

## Tools I work with

![Python, PostgreSQL, FastAPI, AWS, Docker, Kubernetes and GitHub Actions][tool-icons]

**Agents and retrieval** · LangGraph · LangChain · Model Context Protocol (MCP) · pgvector · Pinecone  
**Models and evaluation** · Claude · OpenAI · Amazon Bedrock · Ragas · LangSmith

**M.S. in Computer Science**, AI/ML specialization · Oklahoma City University · GPA 3.9/4.0  
**Claude Certified Architect** · Anthropic · [Verify credential](https://www.credly.com/badges/3cb12b57-e6f1-402f-b8ce-4923907f40d4)

[gbm-art]: https://images.unsplash.com/photo-1579154204601-01588f351e67?w=760&h=200&fit=crop&bri=-28&txt=GlioblastomaGPT&txt-align=bottom,left&txt-pad=26&txt-size=47&txt-color=fff&txt-font=Helvetica%20Neue%20Bold&fm=jpg
[fin-art]: https://images.unsplash.com/photo-1611974789855-9c2a0a7236a3?w=760&h=200&fit=crop&bri=-28&txt=FinSight&txt-align=bottom,left&txt-pad=26&txt-size=47&txt-color=fff&txt-font=Helvetica%20Neue%20Bold&fm=jpg
[pulse-art]: https://images.unsplash.com/photo-1455390582262-044cdead277a?w=760&h=200&fit=crop&bri=-28&txt=AgentPulse&txt-align=bottom,left&txt-pad=26&txt-size=47&txt-color=fff&txt-font=Helvetica%20Neue%20Bold&fm=jpg
[fraud-art]: https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=760&h=200&fit=crop&bri=-28&txt=Fraud%20Pattern%20Detector&txt-align=bottom,left&txt-pad=26&txt-size=47&txt-color=fff&txt-font=Helvetica%20Neue%20Bold&fm=jpg
[cine-art]: https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?w=760&h=200&fit=crop&bri=-28&txt=CineEnglish&txt-align=bottom,left&txt-pad=26&txt-size=47&txt-color=fff&txt-font=Helvetica%20Neue%20Bold&fm=jpg
[credit-art]: https://images.unsplash.com/photo-1563013544-824ae1b704d3?w=760&h=200&fit=crop&bri=-28&txt=Credit%20Risk%20Engine&txt-align=bottom,left&txt-pad=26&txt-size=47&txt-color=fff&txt-font=Helvetica%20Neue%20Bold&fm=jpg
[tool-icons]: https://skillicons.dev/icons?i=python,postgres,fastapi,aws,docker,kubernetes,githubactions&theme=dark

[gbm]: https://github.com/Ravitejas1596/glioblastoma-gpt
[fin]: https://github.com/Ravitejas1596/finsight
[pulse]: https://github.com/Ravitejas1596/agentpulse
[fraud]: https://github.com/Ravitejas1596/fraud-pattern-detector
[cine]: https://github.com/Ravitejas1596/CineEnglish
[credit]: https://github.com/Ravitejas1596/credit-risk-engine

[gbm-demo]: https://glioblastoma-gpt-v1.streamlit.app
[pulse-demo]: https://agentpulse-personalai.streamlit.app
[fraud-demo]: https://huggingface.co/spaces/ravitejas1596/fraud-pattern-detector
[cine-demo]: https://cineenglish-movierecommender.streamlit.app
[credit-demo]: https://huggingface.co/spaces/ravitejas1596/credit-risk-engine
