<div align="center">

# Hi, I'm Pranav Bhandwalkar 👋

**Data Analyst | Building toward Data Science, AI & ML**  
🎓 B.E. (ENTC), Savitribai Phule Pune University (2026) • 📜 Data Analytics & Data Science Certified • 📍 Pune, India

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit_Live_Site-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://pranav-bhandwalkar-portfolio.netlify.app)
[![Resume](https://img.shields.io/badge/Resume-View_PDF-FF4B4B?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://drive.google.com/file/d/1eG-jqH49AcntoT6_HYZn1JBT2GhxmmIW/view?usp=drive_link)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pranavb1041/)
[![Email](https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pranavb1041@gmail.com)

</div>

---

### 👨‍💻 About Me
I am a 2026 B.E. (ENTC) graduate from Dhole Patil College of Engineering (SPPU) with a strong foundation in **Data Analytics**—experienced in turning raw data into clear, actionable business insights using SQL, Python, Power BI, and Tableau.

Alongside analytics, I have a strong interest and growing knowledge in **Data Science, Artificial Intelligence, and Machine Learning**. I enjoy learning how predictive modeling, feature engineering, and modern AI/LLM workflows help businesses move from analyzing past trends to forecasting future outcomes.

- 🔭 **Open to:** Data Analyst, Data Scientist, and AI/ML roles & internships

### 🛠️ Tech Stack & Skills

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau" />
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

| Category | Tools & Technologies |
| :--- | :--- |
| **Analytics & BI** | Power BI (DAX, Power Query), Tableau, Advanced Excel (Pivot Tables, VLOOKUP/XLOOKUP), Data Cleaning, Data Transformation, EDA, KPI Reporting |
| **Programming & Data** | Python (Pandas, NumPy, Matplotlib, Seaborn), SQL (MySQL, PostgreSQL, MS SQL Server, SQLite, CTEs, Window Functions, Joins) |
| **AI / ML & Data Science** | Scikit-learn, Feature Engineering, Predictive Modeling, Statistics, NLP, LLMs, Prompting, Embeddings, RAG Workflows |
| **Data Engineering & Tools** | ETL Pipelines, Data Modeling, Data Warehousing, Query Optimization, FastAPI, REST APIs, Docker, Git, GitHub, Jupyter Notebook, VS Code |

### 📌 Projects Quick Navigation

<table>
  <tr>
    <td>
      <b>1.</b> <a href="https://github.com/pranavb1041/hybrid-log-classifier"><b>⚡ Hybrid Log Classification API</b></a> — <i>FastAPI • BERT • Logistic Regression • DBSCAN • DeepSeek R1 LLM</i><br/>
      <b>2.</b> <a href="https://github.com/pranavb1041/AI-Document-Summarizer"><b>🤖 AI Document Summarizer & Q&A (RAG Application)</b></a> — <i>FastAPI • FAISS • Gemini API • Streamlit • PyMuPDF</i><br/>
      <b>3.</b> <a href="https://github.com/pranavb1041/Credit_Card_Financial_Dashboard"><b>💳 Credit Card Financial & Customer Analytics Dashboard</b></a> — <i>Power BI • SQL • PostgreSQL • DAX • Excel</i>
    </td>
  </tr>
</table>

### ⭐ Featured Projects

#### 1. [⚡ Hybrid Log Classification API](https://github.com/pranavb1041/hybrid-log-classifier)
*Built with: Python • FastAPI • Sentence-Transformers (BERT) • Scikit-learn • DBSCAN • DeepSeek R1 (Groq) • Pandas*
- Built an end-to-end **FastAPI** microservice that routes system logs through a **3-tier hybrid pipeline** (`Regex → BERT + Logistic Regression → LLM`) to minimize latency and API token costs.
- Used **DBSCAN clustering** (`eps=0.2`, cosine distance) on embeddings to discover fixed log patterns for Tier 1 Regex (**20.7%** of logs, zero cost), and trained a **Logistic Regression** classifier on `all-MiniLM-L6-v2` embeddings (**99% test accuracy**, 571 samples) for Tier 2 (**79.0%** of logs).
- Integrated **`deepseek-r1-distill-llama-70b`** via Groq as a Tier 3 fallback for rare/low-sample `LegacyCRM` logs (**0.3%**), **cutting LLM API usage by >99%** compared to an LLM-only pipeline.

<p align="center">
  <a href="https://github.com/pranavb1041/hybrid-log-classifier">
    <img src="https://raw.githubusercontent.com/pranavb1041/hybrid-log-classifier/main/resources/arch.png" alt="Hybrid Log Classification Architecture" width="75%" />
  </a>
</p>

#### 2. [🤖 AI Document Summarizer & Q&A (RAG Application)](https://github.com/pranavb1041/AI-Document-Summarizer)
*Built with: Python • FastAPI • FAISS • Gemini API • Streamlit • PyMuPDF • ReportLab*
- Built an end-to-end **RAG web application** enabling users to upload, summarize, and query multi-format documents (`PDF`, `DOCX`, `TXT`) through a decoupled **FastAPI** backend and **Streamlit** interface.
- Engineered a document processing pipeline using **PyMuPDF** and **python-docx** to extract text, split content into overlapping chunks, and store **384-dimensional local embeddings (`all-MiniLM-L6-v2`)** in **FAISS (`IndexFlatL2`)**.
- Implemented context-aware Q&A and summarization REST endpoints retrieving top-k similar chunks to ground **Google Gemini API** responses with source transparency, alongside automated **JSON** and **PDF** exports via **ReportLab**.

<table>
  <tr>
    <td width="50%" align="center">
      <b>Document Upload & Q&A Interface</b><br/>
      <a href="https://github.com/pranavb1041/AI-Document-Summarizer">
        <img src="https://raw.githubusercontent.com/pranavb1041/AI-Document-Summarizer/main/assets/01_upload_and_question.png" alt="Upload and Question Interface" width="100%" />
      </a>
    </td>
    <td width="50%" align="center">
      <b>Q&A Answer Demo</b><br/>
      <a href="https://github.com/pranavb1041/AI-Document-Summarizer">
        <img src="https://raw.githubusercontent.com/pranavb1041/AI-Document-Summarizer/main/assets/03_qa_answer_demo.png" alt="Q&A Answer Demo" width="100%" />
      </a>
    </td>
  </tr>
</table>

#### 3. [💳 Credit Card Financial & Customer Analytics Dashboard](https://github.com/pranavb1041/Credit_Card_Financial_Dashboard)
*Built with: Power BI • SQL • PostgreSQL • DAX • Excel*
- Developed an end-to-end **PostgreSQL + Power BI** reporting solution analyzing **657K+ transaction records** and customer demographics.
- Engineered custom **DAX measures** and data transformations to track key executive metrics: **$55.4M+ total revenue**, **$45M transaction amount**, **$7.9M interest earned**, and **3.19 Customer Satisfaction Score (CSS)**.
- Uncovered actionable customer spending patterns, card-tier performance, and demographic trends to support data-driven financial decisions.

<table>
  <tr>
    <td width="50%" align="center">
      <b>Transaction Report</b><br/>
      <a href="https://github.com/pranavb1041/Credit_Card_Financial_Dashboard">
        <img src="https://raw.githubusercontent.com/pranavb1041/Credit_Card_Financial_Dashboard/main/transaction_report.png" alt="Transaction Report" width="100%" />
      </a>
    </td>
    <td width="50%" align="center">
      <b>Customer Report</b><br/>
      <a href="https://github.com/pranavb1041/Credit_Card_Financial_Dashboard">
        <img src="https://raw.githubusercontent.com/pranavb1041/Credit_Card_Financial_Dashboard/main/customer_report.png" alt="Customer Report" width="100%" />
      </a>
    </td>
  </tr>
</table>

<div align="center">

### 🏆 Certifications & Credentials

<table>
  <tr>
    <td width="380" align="center" valign="top">
      <b>📊 Data Analytics Professional Certification</b><br/>
      <sub>ETLHive Institute, Kharadi, Pune • 2026</sub>
    </td>
    <td width="380" align="center" valign="top">
      <b>🤖 Data Science Professional Certification</b><br/>
      <sub>ETLHive Institute, Kharadi, Pune • 2026</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://credsverse.com/credentials/88007859-34c0-48bb-974c-cbd1d3756974?preview=1">
        <img src="https://img.shields.io/badge/View_Credential-0A66C2?style=for-the-badge&logo=checkmarx&logoColor=white" alt="View Data Analytics Certificate" />
      </a>
    </td>
    <td align="center">
      <a href="https://credsverse.com/credentials/4bc7d1a5-98a4-47e1-907e-6ed7a5f4646e?preview=1">
        <img src="https://img.shields.io/badge/View_Credential-6C63FF?style=for-the-badge&logo=checkmarx&logoColor=white" alt="View Data Science Certificate" />
      </a>
    </td>
  </tr>
</table>

</div>

### 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=pranavb1041&show_icons=true&hide_border=true" height="150" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=pranavb1041&layout=compact&hide_border=true" height="150" alt="Top Languages" />
</p>
