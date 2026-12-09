<div align="center">

# Raviteja Annam

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=3000&pause=1200&color=34D399&center=true&vCenter=true&width=640&height=50&lines=Agents+act.+Humans+decide.;AI+Architect+%7C+Agentic+AI+Engineer;LangGraph+%7C+RAG+%7C+MCP+%7C+AWS" alt="Agents act. Humans decide.">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ravitejas1596-38bdf8?style=for-the-badge&labelColor=0f1a30)](https://www.linkedin.com/in/ravitejas1596)
[![Email](https://img.shields.io/badge/Email-ravitejas1596%40gmail.com-34d399?style=for-the-badge&labelColor=0f1a30)](mailto:ravitejas1596@gmail.com)
[![Website](https://img.shields.io/badge/Website-ravitejas1596.com-fbbf24?style=for-the-badge&labelColor=0f1a30)](https://ravitejas1596.com)
[![Claude Certified Architect](https://img.shields.io/badge/Anthropic-Claude_Certified_Architect-d97757?style=for-the-badge&labelColor=0f1a30)](https://www.credly.com/badges/3cb12b57-e6f1-402f-b8ce-4923907f40d4)

</div>

**AI Architect at Newbury Partners** · [Claude Certified Architect](https://www.credly.com/badges/3cb12b57-e6f1-402f-b8ce-4923907f40d4) · Sunnyvale, CA · Open to U.S. relocation

I build agents that can wait for a human decision and search systems that cite the records behind an answer. At Newbury, I work on staffing operations and enterprise search. Before that, I built lending tools at Truist and real-time payment systems at Razorpay.

[Production work](#production-work) · [Public projects](#project-gallery) · [Tools](#tools-i-work-with)

## Production work

### Newbury Partners · AI Architect

*Apr 2026 – present*

**StaffingAgent.ai** handles **27+ types of timesheet, pay and billing exceptions** in Bullhorn ATS. I built two LangGraph workflows with durable execution. PostgreSQL checkpoints let a case wait for a human reply and resume by webhook after a worker restart. Claude classifies each reply, and anything below the confidence threshold goes to an operator. Guardrails restrict writes to an audited allowlist, undo them with compensating actions and require independent confirmation for sensitive changes.

<p align="center">
<kbd>Detect</kbd> → <kbd>Contact</kbd> → <kbd>Wait</kbd> → <kbd>Classify</kbd> → <kbd>Review</kbd> → <kbd>Write</kbd>
</p>
<p align="center"><sub>rules on Bullhorn records · SMS or email · PostgreSQL checkpoint · Claude reads the reply · a person decides · constrained Bullhorn update</sub></p>

**Newbury IQ** answers questions about meetings, emails and documents using only sources the user can access. I designed the permission-aware RAG pipeline, added query rewriting and corrective RAG, and built a tool-calling loop that runs tools in parallel and stops after a bounded number of steps. Retrieval changes are scored on Recall@8, MRR and nDCG@8 before release. GraphRAG runs behind a feature flag.

<p align="center">
<kbd>Question</kbd> → <kbd>pgvector semantic search</kbd> + <kbd>PostgreSQL full-text search</kbd> → <kbd>Reciprocal rank fusion</kbd> → <kbd>Cohere rerank (optional)</kbd> → <kbd>Answer with citations</kbd>
</p>

### Sheffield Financial, a division of Truist Bank · AI Engineer

*Jan 2025 – Apr 2026*

I built a LangGraph supervisor that managed context windows and delegated retrieval, risk assessment and response drafting to three agents. The supervisor–worker workflow cut query resolution time by **35%**. Our RAG pipeline made policy lookup **55% faster** across 10,000+ compliance documents. On 500+ reference questions evaluated with Ragas and LangSmith, faithfulness rose **12 points in eight weeks**.

### Razorpay · Senior Data & Machine Learning Engineer

*Feb 2019 – Jul 2023*

I helped design a Kafka and Flink platform that processed **500 million events a day** at under 200 ms latency. Adaptive payment routing recovered about **$4.8M in annual GMV**, and fraud detection reduced chargeback losses by about **$2.1M per year**.

### MUV Technologies Ltd · Cloud Support Engineer

*Jun 2017 – Jan 2019*

I automated operations for 50+ EC2 instances with Python and Bash and supported zero-downtime ERP and CRM migrations to AWS.

## Project gallery

| Agents & applications | Finance & risk |
| :--- | :--- |
| [![GlioblastomaGPT repository][gbm-art]][gbm]<br>After my father’s diagnosis, I built a research companion that searches PubMed and clinical trial records using LangGraph, BM25 and BGE-M3. [Code][gbm] · [Demo][gbm-demo] | [![FinSight repository][fin-art]][fin]<br>Ask a question about NVIDIA’s 10-K. FinSight retrieves and reranks filing passages with FAISS and flags weak evidence for human review. [Code][fin] |
| [![AgentPulse repository][pulse-art]][pulse]<br>Turns study notes into quizzes, schedules reviews with SM-2 spaced repetition and produces a weekly AI newsletter. [Code][pulse] · [Demo][pulse-demo] | [![Fraud Pattern Detector repository][fraud-art]][fraud]<br>Scores a transaction with XGBoost, shows which features drove the score and maps transactions that share identifiers. [Code][fraud] · [Demo][fraud-demo] |
| [![CineEnglish repository][cine-art]][cine]<br>Find a film at your English level, learn words from the subtitles and practice with a personalized quiz. [Code][cine] · [Demo][cine-demo] | [![Credit Risk Engine repository][credit-art]][credit]<br>Explore a borrower’s calibrated probability of default and use SHAP to see which attributes moved the score. [Code][credit] · [Demo][credit-demo] |

## Tools I work with

![Python, PostgreSQL, FastAPI, AWS, Docker, Kubernetes and GitHub Actions][tool-icons]

**Agents and retrieval** · LangGraph · LangChain · Model Context Protocol (MCP) · FastMCP · pgvector · Pinecone · GraphRAG  
**Models and evaluation** · Claude · OpenAI · Gemini · Amazon Bedrock · Ragas · LangSmith  
**Build and ship** · Python · TypeScript · FastAPI · Next.js · PostgreSQL · AWS (ECS Fargate, EKS) · Terraform · CDK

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
