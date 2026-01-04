# 📄 RAG Workflow with n8n, Gemini & Supabase
This project implements a Retrieval-Augmented Generation (RAG) pipeline using n8n, Google Gemini, and Supabase Vector Store. It enables semantic document search and AI-powered question answering over PDF documents.

🚀 Features

📥 PDF ingestion from Google Drive

✂️ Automatic text chunking

🔢 Embedding generation using Google Gemini

🧠 Vector storage in Supabase

💬 Chat-based document querying

🔍 Semantic search (not keyword based)

🤖 AI Agent orchestration with memory

🧠 How It Works
1. Document Ingestion

PDF is downloaded from Google Drive

Text is extracted and chunked

Each chunk is converted into embeddings

Embeddings are stored in Supabase Vector DB

2. Chat & Retrieval

User sends a chat message

AI Agent searches vector database

Relevant document chunks are retrieved

Gemini LLM generates grounded responses

🏗️ Architecture
  1. PDF → Chunking → Embeddings → Vector DB
  2. User Query → Vector Search → Context → LLM → Answer

🔑 Key Concepts

Embeddings: Numerical representation of text meaning

Vector Database: Enables semantic similarity search

RAG: Combines retrieval + generation for accuracy

🧰 Tech Stack

n8n

Google Gemini (Chat + Embeddings)

Supabase Vector Store

LangChain Nodes

✅ Use Cases

Chat with internal documents

Policy & standards Q&A

Knowledge base assistants

Enterprise document search

📌 Notes

Run ingestion workflow whenever documents change

Chat workflow uses stored vectors in real time

Reduces hallucinations significantly

🎯 Final Summary

This workflow transforms static documents into living knowledge that AI can reason over.
Embeddings + vectors allow AI to understand meaning, not just words.


Images:

<img width="1364" height="682" alt="RAG Pipeline and chat model" src="https://github.com/user-attachments/assets/df28c14d-33a4-48fd-9e6f-55be4121ef58" />

<img width="1365" height="682" alt="RAG screenshot" src="https://github.com/user-attachments/assets/b2b18ac5-150f-4328-b750-a737c29dcb9c" />

