# Hi, I'm Jeganathan Duraisamy

**Data Scientist | Machine Learning & Generative AI** · MSc Data Science (University of Surrey) · *Databricks Certified Generative AI Engineer Associate (in progress)*

I build machine learning models and LLM applications in Python and SQL. Most of my recent work is Generative AI: RAG, LangChain, LangGraph and tool-calling agents, built end to end with FastAPI, Docker and proper evaluation.

## 🚀 Latest build: Enterprise Knowledge Retrieval (RAG)

A document Q&A agent that answers only from an organisation's own files, with a citation for every answer.

- Ingests PDF, DOCX, XLSX, HTML, CSV and Markdown with structure-aware extraction that keeps headings, tables and page numbers
- Retrieves access-filtered chunks from Qdrant, so restricted and PII content never reaches the wrong role
- Says "Not found" instead of guessing when the answer isn't in the documents
- Redis exact and semantic caching for repeat questions
- **Results:** accuracy raised from 93% to 100% with zero PII leaks on a 28-question test set; repeat-question latency cut from 3.6s to 2ms

`Python` `FastAPI` `Qdrant` `Redis` `Docker` · [View the repo](https://github.com/jeganathan-duraisamy/enterprise-rag-assistant)

## 🌱 Currently building

- **AI Consulting Copilot:** a LangChain tool-calling agent that answers business questions over 1M+ UK online retail transactions with pandas and SQL (PostgreSQL) tools, served through FastAPI

## 🛠️ Languages and Tools

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=flat&logo=json&logoColor=white)

**ML & Data Science**

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat&logoColor=black)

**Generative AI**

![LLMs](https://img.shields.io/badge/LLMs-412991?style=flat)
![RAG](https://img.shields.io/badge/RAG-5B21B6?style=flat)
![AI Agents](https://img.shields.io/badge/AI_Agents-0F766E?style=flat)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langgraph&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-161616?style=flat&logo=qdrant&logoColor=088F8F)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat&logo=redis&logoColor=white)

**BI, Reporting & Analytics**

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power_Query-F2C811?style=flat&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)

**Cloud Platforms**

![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0089D6?style=flat&logo=microsoft-azure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white)
![Azure Databricks](https://img.shields.io/badge/Azure_Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=flat&logo=amazon-s3&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-00ADD4?style=flat&logo=delta&logoColor=white)

**DevOps & Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)


---

## 📂 Featured Projects

| Project | Description | Stack |
|---------|-------------|-------|
| [🤖 Enterprise Knowledge Retrieval (RAG)](https://github.com/jeganathan-duraisamy/enterprise-rag-assistant) | RAG agent that answers only from an organisation's own documents, cites every answer and filters by role to protect PII. 100% accuracy and zero PII leaks on a 28-question test set; repeat-question latency 3.6s → 2ms | Python, FastAPI, Qdrant, Redis, Docker |
| [🎬 Movie Recommender - Echo Chamber](https://github.com/jeganathan-duraisamy/movie-recommender-echo-chamber) | Hybrid recommender that breaks the filter bubble. Content-Based → Collaborative → SVD, evaluated on diversity, novelty & relevance trade-offs. MovieLens 25M | Python, Scikit-learn, Pandas, NumPy |
| [📉 UK Inflation Prediction](https://github.com/jeganathan-duraisamy/IMPACT-OF-ENERGY-PRICE-IN-THE-INFLATION-OF-THE-UNITED-KINGDOM-) | Predicting UK inflation from energy prices. Multiple Linear Regression → Stepwise → ARIMA forecast. R² 0.87, forecast to mid-2023. 10yrs weekly data | R, forecast, ggplot2, corrplot |
| [🔍 Fraud Risk Detection](https://github.com/jeganathan-duraisamy/fraud-risk-detection) | Fraud classification on 6.3M+ transactions. PR-AUC: 0.999. Leakage-controlled and explainable | Python, Scikit-learn, Random Forest |
| [🧠 NLP NER Classification](https://github.com/jeganathan-duraisamy/nlp-ner-classification) | NER & POS tagging - model comparison of SVM vs RNN and TF-IDF vs Count Vectorization, with error analysis | TensorFlow, Python, Flask |
| [💧 ML Air & Water Quality](https://github.com/jeganathan-duraisamy/ml-air-water-quality) | Benchmarking CatBoost, KNN, MIL, MLP & Q-Learning on environmental datasets. Q-Learning: 100% accuracy | Scikit-learn, Keras, Python |
| [🏠 UK Flight Booking Lakehouse](https://github.com/jeganathan-duraisamy/UK-Flight-Booking-Lakehouse) | Analytics-ready data model for UK flight bookings - cleans raw data into a star schema for BI & reporting. Medallion Bronze → Silver → Gold, SCD Type 2 | Databricks, PySpark, SQL, Delta Lake |


---

📫 **Open to Data Scientist, ML Engineer and GenAI Engineer roles in India** · immediate joiner, relocating from the UK in December 2026
[LinkedIn](https://linkedin.com/in/jegan-d-a57a80236) · [Portfolio](https://www.datascienceportfol.io/jegann9843)
