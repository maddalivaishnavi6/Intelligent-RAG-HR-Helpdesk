# Intelligent RAG-Based HR Help Desk

## Project Overview
An intelligent HR Help Desk application built using Retrieval-Augmented Generation (RAG). It answers employee questions based on HR policy documents and provides source citations.

## Problem Statement
Employees may find it difficult to locate information across multiple HR policy documents. This project provides a question-answering system that retrieves relevant information from HR documents.

## Technologies Used
- Python
- LangChain
- FAISS Vector Database
- Embeddings
- LangChain Expression Language (LCEL)
- Streamlit

## Key Features
- Processes 11 HR policy PDF documents.
- Splits documents into manageable text chunks.
- Uses embeddings for semantic search.
- Stores and retrieves information using FAISS.
- Uses Maximum Marginal Relevance (MMR) retrieval.
- Provides context-based answers with source citations.
- Includes guardrails for out-of-scope questions.

## Project Workflow
1. Load HR policy documents.
2. Split documents into text chunks.
3. Generate embeddings.
4. Store embeddings in FAISS.
5. Retrieve relevant context using MMR.
6. Generate answers using the RAG pipeline.
7. Display answers and source citations through Streamlit.

## Project Type
Generative AI | Retrieval-Augmented Generation | Document Question Answering
