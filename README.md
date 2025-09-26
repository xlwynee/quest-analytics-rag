# Quest Analytics RAG Assistant

This project implements an AI-powered Retrieval-Augmented Generation (RAG) assistant for Quest Analytics.  
It is designed to help researchers quickly analyze scientific papers by loading documents, splitting text into chunks, embedding content, storing embeddings in a vector database, and interacting with the documents through a QA bot interface.

## Features
- Load multiple PDF documents.
- Apply text splitting techniques for efficient retrieval.
- Generate embeddings using Watsonx.ai embedding models.
- Store embeddings in a Chroma vector database.
- Develop a retriever to fetch relevant document segments based on queries.
- Construct a QA bot with LangChain and Watsonx.ai LLMs (Gradio interface with PDF upload and query).

## Tasks Implemented
### Task 1: Load Documents
- Loaded two PDF documents using `PyPDFium2Loader`.
- Combined documents into a single list.

### Task 2: Text Splitting
- Applied `RecursiveCharacterTextSplitter`.
- Used chunk size of 800 and chunk overlap of 100.

### Task 3: Embeddings
- Created embeddings with `WatsonxEmbeddings`.
- Model used: `ibm/slate-30m-english-rtrvr`.
- Verified embedding dimension: 384.

### Task 4: Vector Database
- Created a Chroma vector database.
- Stored embeddings of all text chunks.

### Task 5: Retriever
- Built a retriever from Chroma DB.
- Configured with `k=2` for top relevant results.

### Task 6: QA Bot
- Constructed a RetrievalQA chain with LangChain and Watsonx.ai LLM.
- Integrated a Gradio interface with:
  - PDF upload.
  - Query input.
  - Answer output.

## Demo
![Demo Screenshot](images/demo.png)

## Requirements
- Python 3.9+
- Required libraries are listed in `requirements.txt`:
  - ibm-watsonx-ai==1.0.10
  - langchain==0.2.6
  - langchain-ibm==0.1.8
  - langchain-community==0.2.1
  - chromadb
  - pypdfium2
  - gradio

## Usage in Notebook
- Open the Jupyter/Colab notebook `RAGchatbot.ipynb`.
- Run cells in order to execute tasks 1–6.
- The last cell will launch the Gradio QA bot interface where you can upload a PDF and ask questions.

## Author
Name: Leena Alotaibi  
Email: leenanalotaibi@gmail.com  
GitHub: [xlwynee](https://github.com/xlwynee)
