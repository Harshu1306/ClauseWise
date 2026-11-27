# ClauseWise
# ⚖️ ClauseWise – AI-Powered Legal Document Analyzer

An AI-powered legal document analysis platform that simplifies complex legal contracts using Natural Language Processing (NLP) and Transformer-based models. ClauseWise helps users understand legal documents by extracting important clauses, identifying key entities, classifying contracts, and converting complicated legal language into simple English.

---

## 🚀 Overview

Legal documents often contain complex terminology and lengthy clauses that are difficult for non-legal professionals to understand.

**ClauseWise** addresses this challenge through an intelligent document analysis pipeline that automates legal text processing and provides easy-to-understand insights.

The platform supports PDF, DOCX, and TXT documents and provides an interactive interface for analyzing individual documents and processing multiple clauses.

## ✨ Key Features

### 📄 Document Processing
- Upload legal documents in PDF, DOCX, and TXT formats.
- Extract text from uploaded documents.
- Handle large documents through batch processing.
- Validate uploaded files and handle corrupted or password-protected documents.

### 🤖 AI-Powered Legal Analysis
- **Document Classification:** Identify contract types such as NDA, Employment Agreement, Lease Agreement, and Service Agreement.
- **Clause Extraction:** Separate lengthy legal documents into meaningful clauses.
- **Clause Simplification:** Convert complex legal terminology into simple, understandable English.
- **Named Entity Recognition (NER):** Extract important entities such as parties, organizations, dates, monetary values, obligations, and legal terms.
- **Keyword Search:** Find specific legal terms and relevant clauses quickly.

### ⚡ Advanced Capabilities
- Bulk clause simplification.
- Multi-format document support.
- Structured analysis results.
- Download simplified outputs.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend | FastAPI |
| Frontend | Streamlit |
| NLP / AI | Hugging Face Transformers |
| Deep Learning | PyTorch |
| Embeddings | IBM Granite Embeddings |
| Document Processing | PyPDF, python-docx |
| Data Processing | Pandas |
| Text Processing | Regular Expressions |

---

## 🏗️ System Architecture

ClauseWise follows a frontend-backend architecture.

**1. Frontend – Streamlit**
- Provides an interactive document upload interface.
- Allows users to configure and initiate document analysis.
- Displays extracted clauses, entities, and simplified results.

**2. Backend – FastAPI**
- Receives document processing requests.
- Extracts and processes document content.
- Coordinates NLP-based analysis.
- Returns structured results through REST APIs.

**3. NLP Processing Pipeline**
- Document text extraction.
- Contract classification.
- Clause extraction.
- Named Entity Recognition.
- Legal clause simplification.
- Keyword-based searching.

### Workflow

```text
        User
         |
         v
   Upload Document
    (PDF/DOCX/TXT)
         |
         v
   Streamlit Frontend
         |
         v
    FastAPI Backend
         |
         v
   Text Extraction
         |
         v
  Document Classification
         |
         v
    Clause Extraction
         |
         v
 Named Entity Recognition
         |
         v
   Clause Simplification
         |
         v
    Final Results
         |
         v
  Display / Download
```

---

## 📁 Project Structure

```text
ClauseWise/
│
├── app.py                 # Streamlit frontend
├── main.py                # FastAPI backend
├── smarternz final.py     # Additional processing module
├── test_ner.py            # NER testing
├── requirements.txt       # Project dependencies
├── readme.md              # Project documentation
│
└── ...
```

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.8 or higher
- Git
- pip (Python package manager)

### 1. Clone the Repository

```bash
git clone https://github.com/Harshu1306/ClauseWise.git
cd ClauseWise
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the Backend

Open a terminal and run:

```bash
uvicorn main:app --reload
```

The FastAPI backend will be available at:

`http://127.0.0.1:8000`

API documentation:

`http://127.0.0.1:8000/docs`

### 5. Start the Frontend

Open another terminal, activate the virtual environment, and run:

```bash
streamlit run app.py
```

The Streamlit application will be available at:

`http://localhost:8501`

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/extract` | Extract text from uploaded documents |
| POST | `/simplify` | Simplify individual legal clauses |
| POST | `/bulk_simplify` | Simplify multiple clauses |
| POST | `/classify` | Classify legal document types |
| POST | `/ner` | Extract named entities |
| GET | `/health` | Check backend health |

---

## 🎯 Key Use Cases

- Understanding complex legal agreements.
- Identifying important contractual obligations.
- Extracting parties, dates, and monetary values.
- Reviewing employment and rental agreements.
- Quickly locating specific clauses.
- Simplifying legal terminology for non-legal users.

---

