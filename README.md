# Sweety Sharma

**AI Engineer** based in Esslingen (near Stuttgart), Germany, with an M.Sc. in Data Science from Friedrich-Alexander-Universität Erlangen-Nürnberg.

I build LLM systems that people use every day, and I focus on the question that comes after the prototype: does it actually hold up? At Evocenta I work on conversational AI for voice and email assistants, from intent classification and vector databases to agent benchmarking across 1,295 use cases. At Hugo Boss I reduced chatbot hallucinations by 30% with a semantic routing layer and built an Excel ingestion pipeline used by 17,000+ employees. At Siemens Healthineers I worked on data pipelines, data quality and forecasting.

Much of my work is on German and English data, and evaluation is the part I care about most: test datasets, LLM-as-a-judge, guardrails, and measuring quality, cost and latency before and after release.

<br>

## Skills

Python is my primary language. On the LLM side: LangGraph, LangChain, LlamaIndex, MCP, DSPy, NeMo Guardrails, RAGAS, embeddings, hybrid search and reranking, with Azure OpenAI, AWS Bedrock, Gemini and Groq. For production: FastAPI, Pydantic, Pytest, Docker, Kubernetes, CI/CD (GitHub Actions, Azure DevOps) and Logfire monitoring. Data: SQL, PostgreSQL (pgvector), Qdrant, Neo4j, MongoDB, Snowflake, Power BI. Machine learning: PyTorch, scikit-learn, Hugging Face Transformers.

<br>

## Projects

### Production-Grade RAG on Noisy Enterprise Documents

A documentation assistant that answers questions about Kubernetes and Databricks, even though the vector database also contains unrelated noise documents, users ask questions the documents cannot answer, and some inputs are attacks or contain personal data.

The pipeline is a LangGraph agent with two-stage retrieval (hybrid search plus reranking), a measured relevance threshold so it declines unanswerable questions instead of inventing answers, input and output guardrails, PII handling, and an MCP server. It is evaluated with RAGAS on English and German golden datasets, covered by automated tests, monitored with Logfire, and deployable with Docker and Kubernetes. Replacing NeMo's built-in intent detection with an LLM classifier raised guardrail accuracy from 3/6 to 6/6 on the test set.

**Tech Stack:** Python, LangGraph, FastAPI, Qdrant, RAGAS, NeMo Guardrails, MCP, Logfire, Docker, Kubernetes, Pytest

**Live Demo:** https://sweety-rag-assistant.streamlit.app

[View on GitHub](https://github.com/sweetyAT/production-grade-rag)

<br>

### On-Device EMG Gesture Recognition for Spinal Cord Injury Patients (Master's Thesis)

EMG-based hand interfaces for people with spinal cord injury usually need an expert for sensor setup, calibration and classifier training. For my Master's thesis at FAU, I built a self-contained Android app with Unity (C#) in which users record their own training data, train a personal classifier on the phone and use it for real-time gesture recognition, with no expert or internet connection needed.

The 32-channel sEMG stream (2,000 Hz) is filtered, windowed and turned into 194 features, then classified by a small neural network trained on the device in under 30 seconds. In a study with 15 participants, accuracy fell from 91.5% with 3 gestures to 54.3% with 9, mostly for finger and pinch gestures, while usability scored 83.7 on the System Usability Scale.

**Tech Stack:** Unity, C#, Android, on-device MLP, signal processing, Python (statistics, UMAP)

[View on GitHub](https://github.com/sweetyAT/emg-gesture-recognition-thesis)

<br>

### Intent Classification Benchmark: German vs. English

Voice and email assistants route every request to an intent, but most intent benchmarks are English-only. This benchmark measures how much accuracy a German deployment gives up, using MASSIVE (60 intents), where every test sentence exists in both languages, so the gap is measured on the same requests.

I compared TF-IDF, multilingual e5 embeddings with logistic regression and kNN, a fine-tuned multilingual MiniLM, and an open LLM (gpt-oss-20b via Groq, zero- and few-shot). Every neural model lost 4 to 6 points in German (e5: 86.2% to 81.9%, LLM: 80.9% to 75.9%, McNemar p < 0.0001), while character TF-IDF barely moved (83.9% to 83.0%, not significant). Training only on English and testing on German dropped accuracy to 70.0%, and the LLM did not beat the trained e5 classifier.

**Tech Stack:** Python, scikit-learn, sentence-transformers, Hugging Face Transformers, Groq API, SciPy (McNemar test), Streamlit, Pytest

[View on GitHub](https://github.com/sweetyAT/intent-bench-de-en)

<br>

### Does an LLM Judge Treat German Answers Differently from English Ones?

LLM judges are widely used to evaluate chatbots and RAG systems, but most judge validation is done in English. This pilot study shows the same human-labelled MT-Bench answer pairs to a judge in English and in German and checks whether its verdicts change.

The judge (gpt-oss-20b) agreed with human verdicts in 84.7% of cases in English and 82.2% in German. The difference was not statistically significant (McNemar p = 0.55), and the study also measured position bias, cost and latency. The same judge is used for RAGAS evaluation in the RAG project above, so the results show how far its German evaluations can be trusted.

**Tech Stack:** Python, Groq, statistical testing (McNemar), MT-Bench

[View on GitHub](https://github.com/sweetyAT/llm-judge-language-bias)

<br>

### Deep Learning for Breast Cancer Detection (FAU MaD Lab)

ResNet50 and VGG16 models trained on mammograms (CBIS-DDSM), reaching 77% test accuracy on 5-class patch classification. Training on overlapping lesion patches raised whole-image AUC from 0.71 to 0.76, and up to 0.78.

**Tech Stack:** Python, PyTorch, ResNet50, VGG16, Medical Imaging

[View on GitHub](https://github.com/sweetyAT/breast_cancer_detection)

<br>

### AI-Driven SAP ABAP Code Parsing (HUBAP Hackathon, team project)

A local SAP MCP server connected to GitHub Copilot in Eclipse and VS Code, using Neo4j vector search, MongoDB and Azure Blob Storage for AI-driven ABAP code parsing and knowledge retrieval.

**Tech Stack:** Python, MCP, Neo4j, MongoDB, Azure Blob Storage, GitHub Copilot

<br>

### Data Engineering Tools

- [Data Quality & Validation Framework](https://github.com/sweetyAT/data_quality_framework): checks any CSV for missing values, wrong types, outliers and schema mismatches, with a Streamlit UI and optional Slack alerts.
- [CSV-JSON Data Transformation Pipeline](https://github.com/sweetyAT/CSV-JSON-Target-Schema-Data-Transformation-Pipeline): transforms raw CSV files into validated, schema-aligned JSON.

<br>

## Contact

**LinkedIn:** https://www.linkedin.com/in/sweety-sharma-75b69b18b/

**Email:** sweetysh0608@gmail.com
