# 📚 Building Chat with PDF using RAG (Retrieval-Augmented Generation)

## 🚀 Project Overview

This project implements a **Chat with PDF system** using:

-   LangChain
-   Google Gemini (LLM + Embeddings)
-   Qdrant (Vector Database)
-   Docker (for Qdrant service)
-   Python CLI interface

The system allows users to:

👉 Ask questions about a PDF document\
👉 Retrieve relevant chunks from the PDF\
👉 Generate context-aware answers using Gemini

This is a complete **RAG (Retrieval-Augmented Generation) pipeline**.

------------------------------------------------------------------------

# 🎯 Problem Statement

Large Language Models (LLMs):

-   Do NOT have access to your private PDFs
-   Cannot remember custom documents
-   May hallucinate when lacking context
-   Cannot search long documents efficiently

Organizations need a way to:

-   Query internal documents
-   Extract knowledge from PDFs
-   Build private AI assistants
-   Avoid hallucinations
-   Provide source citations (page numbers)

This project solves that by implementing a **RAG architecture**.

------------------------------------------------------------------------

# 💡 Why This Project is Important

## ✅ Eliminates Hallucinations

Answers are generated strictly from retrieved PDF context.

## ✅ Enables Private Document AI

Useful for: - Enterprise documentation - Legal contracts - Financial
reports - Research papers - Internal knowledge bases

## ✅ Scalable Architecture

Can evolve into: - Enterprise AI assistant - Multi-document search
system - Knowledge base chatbot - Internal company copilot

------------------------------------------------------------------------

# 🏗️ Architecture Overview

PDF\
↓\
Text Chunking\
↓\
Gemini Embeddings\
↓\
Qdrant Vector Database\
↓\
User Query\
↓\
Similarity Search\
↓\
LLM Generates Answer Using Retrieved Context

------------------------------------------------------------------------

# 📁 Project Structure

    BUILDING CHAT WITH PDF PROJECT USING RAG/
    │
    ├── venv/
    ├── .env
    ├── all.pdf
    ├── chat.py
    ├── index.py
    ├── docker-compose.yml
    ├── requirements.txt
    ├── README.md
    └── .gitignore

------------------------------------------------------------------------

# ⚙️ Technologies Used

-   Python 3.10+
-   LangChain
-   Google Generative AI (Gemini)
-   Qdrant Vector Database
-   Docker
-   Dotenv
-   Recursive Text Splitter

------------------------------------------------------------------------

# 🧠 How It Works

## Step 1: Index PDF

Run:

    python index.py

This: - Loads PDF - Splits into chunks - Generates embeddings - Stores
vectors in Qdrant

------------------------------------------------------------------------

## Step 2: Ask Questions

Run:

    python chat.py

This: - Accepts user query - Retrieves relevant chunks - Sends context
to Gemini - Returns grounded answer with page references

------------------------------------------------------------------------

# 🐳 Running Qdrant via Docker

    docker-compose up -d

Qdrant runs at:

    http://localhost:6333

------------------------------------------------------------------------

# 🔐 Environment Variables

Create `.env` file:

    GOOGLE_API_KEY=your_api_key_here

⚠️ Never hardcode API keys.

------------------------------------------------------------------------

# 🚀 When To Use This Project

-   Enterprise document search
-   AI-powered knowledge base
-   Research assistant
-   Legal/financial document analysis
-   Internal company chatbot

------------------------------------------------------------------------

# 📈 Resume Value

Demonstrates:

-   RAG pipeline implementation
-   Vector database integration
-   Embedding generation
-   LLM orchestration
-   Docker-based deployment
-   Context-aware AI systems

------------------------------------------------------------------------

# 🔮 Future Improvements

-   Add web UI (Streamlit / FastAPI)
-   Multi-PDF support
-   Metadata filtering
-   Citation formatting
-   Streaming responses
-   Cloud deployment

------------------------------------------------------------------------
