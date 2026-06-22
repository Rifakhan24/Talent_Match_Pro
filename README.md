# 💼 TalentMatch Pro: Intelligent Resume Screening and Candidate Ranking System

TalentMatch Pro is an AI-powered recruitment solution designed to automate the initial screening and ranking of job applications. By combining semantic similarity processing and Generative AI, the system matches candidate resumes against job descriptions to generate a ranked leaderboard with structured, clear qualitative insights.

---

## 🎯 Project Overview & Key Features

* **Dual Input Interface:** Toggles seamlessly between uploading a Job Description (JD) as a PDF or pasting raw description text.
* **Automated Extraction:** Automatically parses files to extract the precise Job Title and Candidate Names without manual entry.
* **Semantic Match Scoring:** Leverages SpaCy and Sentence Transformers to calculate accurate contextual similarity scores (0-100%), moving beyond simple keyword matching.
* **Structured Insights Cell:** Generates unified candidate summaries cleanly divided under preset design pills: Aligned Competency, Other Strengths, and Gaps Identified.
* **Holistic Resume Scan:** The interactive Q&A tab bypasses chunk limitations to read the entire full-text resume context, capturing competition wins, academic projects, and certifications.
* **Dynamic Excel Export:** Generates formatted multi-sheet Excel files with the job specification on Sheet 1 and separated, color-coded candidate evaluations on Sheet 2.

---

## ⚙️ How to Get Started

### 1. Prerequisites & Environment Setup
Ensure you have Python 3.8+ installed, then run the following command to install the required packages:

```bash
pip install streamlit pandas numpy pdfplumber sentence-transformers faiss-cpu groq openpyxl spacy
python -m spacy download en_core_web_md
