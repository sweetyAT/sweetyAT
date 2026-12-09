# Sweety Sharma

**Data Scientist** in Esslingen (near Stuttgart), Germany · M.Sc. Data Science, FAU Erlangen-Nürnberg

I build and test AI assistants in German and English. At Evocenta I work on phone, chat and email assistants for clients such as the Bundeswehr, DGUV and VHS. Before that I worked on generative AI at Hugo Boss and on data at Siemens Healthineers, after three years in software quality assurance in India. Because of that background, I measure every change I make to an AI system.

## Skills

- **LLM & agents:** LangGraph, LangChain, LlamaIndex, MCP, DSPy, NeMo Guardrails, AWS Bedrock, Azure OpenAI, Groq
- **Evaluation:** RAGAS, LLM-as-a-judge, golden datasets, Pytest
- **Production:** FastAPI, Docker, Kubernetes, GitHub Actions, Azure DevOps, Logfire
- **Data & ML:** SQL, PostgreSQL / pgvector, Qdrant, Snowflake, Power BI, PyTorch, scikit-learn, Hugging Face

## Projects

### Multi-Agent Customer Service Desk
A German/English AI service desk built twice, as a single agent and as a multi-agent team, and tested on 150 labelled customer emails to see which works better.
**Result:** hybrid search raised retrieval accuracy from 90% to 98%.
**Stack:** Python, MCP, Qdrant, SQLite, Groq

### Production-Grade RAG on Noisy Enterprise Documents
A document assistant that answers questions from Kubernetes and Databricks documentation and says "I don't know" when the documents have no answer.
**Result:** blocking of harmful and off-topic questions rose from 50% to 100% on the test set.
**Stack:** LangGraph, FastAPI, Qdrant, RAGAS, NeMo Guardrails, MCP, Docker
[Live demo](https://sweety-rag-assistant.streamlit.app) · [Code](https://github.com/sweetyAT/production-grade-rag)

### Intent Classification Benchmark: German vs. English
Measures how much accuracy intent recognition loses in German, using the same 60-intent requests in both languages.
**Result:** neural models and LLMs lost 4–6 points in German, while a simple character TF-IDF model held 83%.
**Stack:** scikit-learn, sentence-transformers, Hugging Face, Groq, Streamlit
[Code](https://github.com/sweetyAT/intent-bench-de-en)

### LLM-as-a-Judge: German vs. English
Tests whether an AI judge grades the same answers differently when they are in German.
**Result:** 84.7% agreement with human ratings in English and 82.2% in German, with no significant difference.
**Stack:** Python, Groq, SciPy
[Code](https://github.com/sweetyAT/llm-judge-language-bias)

### EMG Gesture Recognition on Android (Master's thesis)
An app for people with spinal cord injury that trains a personal gesture model on the phone in under 30 seconds, with no expert needed.
**Result:** 91.5% accuracy with 3 gestures in a 15-person study, and a usability score of 83.7 out of 100.
**Stack:** Unity, C#, Android, Python
[Code](https://github.com/sweetyAT/emg-gesture-recognition-thesis)

### Breast Cancer Detection on Mammograms (FAU MaD Lab)
Deep learning models that find and classify abnormalities in mammograms.
**Result:** 77% test accuracy on region classification; whole-image AUC improved from 0.71 to 0.76.
**Stack:** PyTorch, ResNet50, VGG16
[Code](https://github.com/sweetyAT/breast_cancer_detection)

## More on my GitHub

[Data Quality & Validation Framework](https://github.com/sweetyAT/data_quality_framework) · [CSV-JSON Data Transformation Pipeline](https://github.com/sweetyAT/CSV-JSON-Target-Schema-Data-Transformation-Pipeline)

## Contact

[Portfolio](https://sweetyat.github.io) · [LinkedIn](https://www.linkedin.com/in/sweety-sharma-75b69b18b/) · sweetysh0608@gmail.com
