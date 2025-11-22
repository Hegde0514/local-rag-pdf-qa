 🧠 Local RAG PDF Question-Answering System
AI-powered semantic search & Q&A over PDF documents — fully offline, fast & production-ready
🚀 Overview

This project is a Local Retrieval-Augmented Generation (RAG) system that allows users to upload a PDF file, extract text, create Sentence-Transformers embeddings, store them in a FAISS vector index, and perform semantic search to answer questions without using any external API.

It is completely offline, making it ideal for
✔️ Students
✔️ Interview preparation
✔️ Enterprises with privacy rules
✔️ Research papers search
✔️ Resume or notes summarization

🧩 Key Features

📄 Upload any PDF (notes, textbooks, resumes, research papers, exam papers)

✂️ Extract & chunk text smartly

🔍 Local semantic search using FAISS (no API required)

🧠 Sentence-Transformers embeddings

⚡ Instant results with top-matching passages

🖥️ Streamlit UI for super clean user experience

🔐 100% Offline — zero cloud dependence

🏗️ Tech Stack
Component	Library
Embedding Model	Sentence-Transformers
Vector Store	FAISS-CPU
UI Framework	Streamlit
PDF Processing	PyPDF
Language	Python
📂 Project Structure
local-rag-pdf-qa/
│── app.py                # Main Streamlit app
│── requirements.txt      # Python dependencies
│── README.md             # Documentation
└── vector_store/         # (Auto-created) FAISS index files

⚙️ Installation
1️⃣ Clone the repository
git clone https://github.com/Hegde0514/local-rag-pdf-qa.git
cd local-rag-pdf-qa

2️⃣ Install dependencies
pip install -r requirements.txt

▶️ Run the Application
streamlit run app.py


Your browser will open automatically with the UI.

🖼️ Demo Flow (Recommended to add screenshots later)

1. Upload PDF
2. System extracts text + builds FAISS embeddings
3. Ask any question related to the PDF
4. System returns top relevant passages

🧮 How the System Works (Architecture)
PDF → Text Extraction → Chunking → Embeddings → Vector Search → Results


PDF Input

Text is extracted (PyPDF)

Chunks created using sliding-window technique

Embed each chunk with Sentence-Transformers

Store vectors in FAISS index

User question → converted to embedding

Similarity search → return best answers

🧪 Example Use Cases

✔️ Summarize textbooks
✔️ Extract important questions
✔️ Research paper understanding
✔️ PDF-based chatbot
✔️ Resume keyword matching
✔️ Notes revision helper

🛣️ Future Improvements

Add LLM answer generation on top of retrieved chunks

Support for multiple PDFs

Add caching for faster repeated queries

Export search results as PDF

Add OCR for scanned PDFs
