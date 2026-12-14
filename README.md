<div align="center">

# Raviteja Annam

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=3000&pause=1200&color=34D399&center=true&vCenter=true&width=640&height=50&lines=Agents+act.+Humans+decide.;Senior+AI+Engineer+%7C+Multi-Agent+Systems;LangGraph+%7C+Hybrid+RAG+%7C+MCP+%7C+AWS" alt="Agents act. Humans decide.">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ravitejas1596-38bdf8?style=for-the-badge&labelColor=0f1a30)](https://www.linkedin.com/in/ravitejas1596)
[![Email](https://img.shields.io/badge/Email-ravitejas1596%40gmail.com-34d399?style=for-the-badge&labelColor=0f1a30)](mailto:ravitejas1596@gmail.com)
[![Website](https://img.shields.io/badge/Website-ravitejas1596.com-fbbf24?style=for-the-badge&labelColor=0f1a30)](https://ravitejas1596.com)
[![Claude Certified Architect](https://img.shields.io/badge/Anthropic-Claude_Certified_Architect-d97757?style=for-the-badge&labelColor=0f1a30)](https://www.credly.com/badges/3cb12b57-e6f1-402f-b8ce-4923907f40d4)

</div>

**Senior AI Engineer at Newbury Partners** · [Claude Certified Architect](https://www.credly.com/badges/3cb12b57-e6f1-402f-b8ce-4923907f40d4) · Sunnyvale, CA

I build stateful multi-agent systems that pause cleanly for human decisions and hybrid RAG pipelines that cite the exact records behind every answer. At Newbury Partners, I architect staffing resolution agents and enterprise knowledge systems on AWS. Previously, I built **Truist Assist** at Sheffield Financial (Truist Bank) and real-time ML pipelines at Razorpay.

[Production work](#production-work) · [Public projects](#project-gallery) · [Tools](#tools-i-work-with)

## Production work

### Newbury Partners · Senior AI Engineer

*Apr 2026 – Present*

**StaffingAgent.ai** is an autonomous multi-agent resolution platform for **27+ types of timesheet, pay, and billing discrepancies** in Bullhorn ATS—cutting manual operations resolution time by **~62%**. I architected stateful **LangGraph** workflows with **PostgreSQL checkpointers** and event-driven **Twilio SMS / Amazon SES** listeners that suspend and resume multi-day threads with **99.8%** state recovery reliability. Modular **Claude** and OpenAI prompts with **Pydantic** structured outputs classify replies at **94%** first-pass accuracy, routing low-confidence cases (`< 0.85`) to human review with grounded historical precedents (**~45%** faster sign-off), zero-trust **FastAPI** JWT/RBAC tool boundaries, and **LangSmith** LLM-as-a-judge CI/CD evals (**< 2%** hallucination rate across **150+** scenarios).

<p align="center">
<kbd>Triage Agent</kbd> → <kbd>Outreach</kbd> → <kbd>Checkpoint</kbd> → <kbd>Classify</kbd> → <kbd>HITL Review</kbd> → <kbd>Verified Write</kbd>
</p>
<p align="center"><sub>LangGraph anomaly diagnosis · Twilio SMS &amp; SES · PostgreSQL state · Claude + Pydantic · precedent-guided review · RBAC Bullhorn mutation</sub></p>

**Newbury IQ** answers questions across SharePoint, Fathom, and HubSpot using strict RBAC/RLS permission filtering and claim-level citation verification (**97%** faithfulness). I built a **FastAPI/LangGraph** parallel `asyncio` tool-calling loop with multi-model routing (**Claude, OpenAI, Gemini**) that cut p95 latency by **~38%** and token spend by **~28%**. Combining **pgvector**, PostgreSQL BM25 full-text search, Reciprocal Rank Fusion, **Cohere Rerank** on Bedrock, and **Graphiti/FalkorDB** GraphRAG boosted **Recall@8 by 19%** and **nDCG@8 by 16%**, while automated negative-rejection evals lifted unanswerable-query refusal accuracy from **74% to 96%**.

<p align="center">
<kbd>Query</kbd> → <kbd>pgvector</kbd> + <kbd>BM25 Full-Text</kbd> → <kbd>RRF Fusion</kbd> → <kbd>Cohere Rerank</kbd> → <kbd>Cited Answer</kbd>
</p>

### Sheffield Financial, a division of Truist Bank · AI Engineer

*Jan 2025 – Apr 2026*

**Truist Assist** is a multi-agent lending and policy assistant deployed on **Amazon EKS** (Terraform). I built a hierarchical **LangGraph** supervisor–worker workflow delegating policy retrieval, credit risk assessment, and borrower response drafting to specialist sub-agents—automating **~55%** of routine lending inquiries while escalating high-risk cases to human underwriters. Using **Ragas** and **LangSmith** evals to tune chunking, **Sentence Transformers** embeddings, and prompts in LangChain/Pinecone lifted faithfulness and context precision by **~22%**, while standardized **Model Context Protocol (MCP)** servers and complexity-based model routing cut LLM inference spend by **~32%**.

### Razorpay · Senior Data & Machine Learning Engineer

*Feb 2019 – Jul 2023*

I built real-time streaming feature pipelines on **Apache Flink, Kafka, and Delta Lake** processing **10M+ daily payment events** at sub-100ms freshness. Developing **XGBoost** and **PyTorch Geometric** GNN fraud models cut false-positive blocks by **~18%** and lifted fraud catch rates by **~14%**, while **Thompson Sampling** bandits boosted payment authorization rates by **~2.4%** and **SageMaker** credit models with **SHAP/LIME** reduced manual underwriting review time by **~30%**.

### MUV Technologies Ltd · Cloud Support Engineer

*Jun 2017 – Jan 2019*

I managed **AWS EC2** infrastructure and enterprise ERP/CRM cloud migrations, automating Python and Bash ETL pipelines (**~40%** less manual load effort) and **CloudWatch** alerting (**~35%** faster incident detection).

## Project gallery

| Agents & applications | Finance & risk |
| :--- | :--- |
| [![GlioblastomaGPT repository][gbm-art]][gbm]<br>After my father’s diagnosis, I built a research companion that searches PubMed and clinical trial records using LangGraph, BM25 and BGE-M3. [Code][gbm] · [Demo][gbm-demo] | [![FinSight repository][fin-art]][fin]<br>Ask a question about NVIDIA’s 10-K. FinSight retrieves and reranks filing passages with FAISS and flags weak evidence for human review. [Code][fin] |
| [![AgentPulse repository][pulse-art]][pulse]<br>Turns study notes into quizzes, schedules reviews with SM-2 spaced repetition and produces a weekly AI newsletter. [Code][pulse] · [Demo][pulse-demo] | [![Fraud Pattern Detector repository][fraud-art]][fraud]<br>Scores a transaction with XGBoost, shows which features drove the score and maps transactions that share identifiers. [Code][fraud] · [Demo][fraud-demo] |
| [![CineEnglish repository][cine-art]][cine]<br>Find a film at your English level, learn words from the subtitles and practice with a personalized quiz. [Code][cine] · [Demo][cine-demo] | [![Credit Risk Engine repository][credit-art]][credit]<br>Explore a borrower’s calibrated probability of default and use SHAP to see which attributes moved the score. [Code][credit] · [Demo][credit-demo] |

## Tools I work with

![Python, PostgreSQL, FastAPI, AWS, Docker, Kubernetes and GitHub Actions][tool-icons]

**Agents and retrieval** · LangGraph · LangChain · Model Context Protocol (MCP) · FastMCP · pgvector · Pinecone · GraphRAG (Graphiti, FalkorDB)  
**Models and evaluation** · Claude · OpenAI · Gemini · Amazon Bedrock · Ragas · LangSmith · LLM-as-a-Judge  
**Build and ship** · Python · TypeScript · FastAPI · Next.js · PostgreSQL · AWS (ECS Fargate, EKS, SageMaker) · Terraform · CDK

**M.S. in Computer Science**, AI/ML specialization · Oklahoma City University · GPA 3.9/4.0  
**Claude Certified Architect – Foundations** · Anthropic · [Verify credential](https://www.credly.com/badges/3cb12b57-e6f1-402f-b8ce-4923907f40d4)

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
