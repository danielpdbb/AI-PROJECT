# RAG AI Chatbot — PDF Chat, Exam Generator & Notes Formatter

An intelligent AI-powered application built with **Retrieval-Augmented Generation (RAG)** that lets you chat with your PDFs, generate customizable test exams, and reformat messy Word document notes into clean, readable content.

---

## Features

### 1. PDF Chatbot (RAG)
- Upload one or multiple PDF files
- Ask natural language questions about the content
- Get accurate, context-aware answers with source references
- Maintains conversation history for follow-up questions
- Uses vector embeddings for semantic search over document chunks

### 2. Test Exam Generator
- Generate test exams based on uploaded PDF content
- **Customizable options:**
  - Number of items (e.g., 10, 20, 50 questions)
  - Question types: Multiple Choice, True/False, Identification, Essay
  - Difficulty level: Easy, Medium, Hard
  - Specific topics/sections to focus on
- Properly formatted output with:
  - Numbered questions
  - Answer choices (for MCQ)
  - Answer key section
- Export exams to PDF or Word format

### 3. Notes Formatter
- Upload Word documents (.docx) with messy or unstructured notes
- AI analyzes and restructures the content for readability
- Formatting improvements include:
  - Proper headings and subheadings
  - Bullet points and numbered lists
  - Bold/italic emphasis on key terms
  - Table creation where appropriate
  - Consistent spacing and indentation
- Download the reformatted notes as a clean Word document or PDF

---

## Tech Stack

| Layer           | Technology                        |
|-----------------|-----------------------------------|
| **Frontend**    | Streamlit                         |
| **Backend**     | Python                            |
| **LLM**        | OpenAI GPT-4o (or GPT-3.5-turbo) |
| **Embeddings**  | OpenAI `text-embedding-3-small`   |
| **Vector Store**| FAISS (local) or ChromaDB         |
| **PDF Parsing** | PyPDF2 / pdfplumber               |
| **Word Parsing**| python-docx                       |
| **RAG Framework** | LangChain                       |

---

## Project Structure

```
AI PROJECT/
│
├── readme.md                  # Project documentation
├── requirements.txt           # Python dependencies
├── .env                       # API keys (not committed)
├── app.py                     # Main Streamlit application
│
├── src/
│   ├── __init__.py
│   ├── pdf_loader.py          # PDF ingestion and chunking
│   ├── vector_store.py        # Embedding generation & FAISS index
│   ├── rag_chain.py           # RAG question-answering chain
│   ├── exam_generator.py      # Test exam generation logic
│   ├── notes_formatter.py     # Word document notes reformatter
│   └── export.py              # Export utilities (PDF/Word output)
│
├── prompts/
│   ├── chat_prompt.txt        # System prompt for PDF chatbot
│   ├── exam_prompt.txt        # System prompt for exam generation
│   └── formatter_prompt.txt   # System prompt for notes formatting
│
├── uploads/                   # Temporary uploaded files
├── outputs/                   # Generated exams & formatted notes
└── vectorstore/               # Persisted FAISS index data
```

---

## Setup & Installation

### Prerequisites
- Python 3.10+
- An OpenAI API key ([get one here](https://platform.openai.com/api-keys))

### 1. Clone / Navigate to the Project

```bash
cd "AI PROJECT"
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=sk-your-api-key-here
```

### 5. Run the Application

```bash
streamlit run app.py
```

The app will open at `http://localhost:8501`.

---

## Usage Guide

### PDF Chatbot
1. Navigate to the **"Chat with PDF"** tab
2. Upload one or more PDF files using the file uploader
3. Wait for processing (chunking + embedding)
4. Type your question in the chat input
5. Receive AI-generated answers grounded in your document content

### Exam Generator
1. Navigate to the **"Generate Exam"** tab
2. Upload the PDF(s) you want to base the exam on
3. Configure your exam:
   - Set the **number of items** (e.g., 25)
   - Choose **question type(s)** (MCQ, True/False, etc.)
   - Select **difficulty level**
4. Click **"Generate Exam"**
5. Review and download the formatted exam with answer key

### Notes Formatter
1. Navigate to the **"Format Notes"** tab
2. Upload your Word document (.docx)
3. Optionally choose a formatting style (outline, Cornell, summary)
4. Click **"Format Notes"**
5. Preview the reformatted content
6. Download as a clean .docx or .pdf file

---

## Dependencies

```
streamlit
langchain
langchain-openai
langchain-community
openai
faiss-cpu
chromadb
PyPDF2
pdfplumber
python-docx
python-dotenv
tiktoken
fpdf2
```

---

## Architecture Overview

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│  PDF Upload  │────▶│  Text Chunks │────▶│  Vector Embeddings│
└──────────────┘     └──────────────┘     └────────┬─────────┘
                                                   │
                                                   ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│  User Query  │────▶│   Retriever  │────▶│  Relevant Chunks │
└──────────────┘     └──────────────┘     └────────┬─────────┘
                                                   │
                                                   ▼
                                          ┌──────────────────┐
                                          │   LLM (GPT-4o)   │
                                          │  + System Prompt  │
                                          └────────┬─────────┘
                                                   │
                                                   ▼
                                          ┌──────────────────┐
                                          │  Answer / Exam / │
                                          │ Formatted Notes   │
                                          └──────────────────┘
```

### How RAG Works in This App
1. **Ingestion** — PDFs/Word docs are parsed and split into overlapping text chunks (~500-1000 tokens each)
2. **Embedding** — Each chunk is converted to a vector using OpenAI's embedding model
3. **Storage** — Vectors are stored in a FAISS index for fast similarity search
4. **Retrieval** — When a user asks a question, the query is embedded and the top-k most similar chunks are retrieved
5. **Generation** — The retrieved chunks are passed as context to GPT-4o, which generates a grounded response

---

## Roadmap

- [x] Project planning & README
- [ ] Set up project structure and dependencies
- [ ] Implement PDF ingestion and chunking
- [ ] Build vector store with FAISS
- [ ] Create RAG chat chain with LangChain
- [ ] Build Streamlit UI for PDF chatbot
- [ ] Implement exam generator with customizable options
- [ ] Implement notes formatter for Word documents
- [ ] Add export functionality (PDF/Word)
- [ ] Testing and polish

---

## License

This project is for educational/personal use.

---

## Contributing

This is a personal project. Feel free to fork and adapt for your own use.
