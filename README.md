# On-Device-AI-Assistant
Offline AI-powered PDF Question Answering Assistant using Ollama, Llama 3.2, FAISS and RAG.
# On-Device AI Assistant

An offline AI-powered PDF Question Answering Assistant using Python, Ollama, Llama 3.2, FAISS and Retrieval-Augmented Generation (RAG).

## Project Overview

This project aims to build a privacy-focused AI assistant that can answer questions from educational PDF documents using a locally running language model.

The project is being developed as part of the Reducate.ai AI and Data Science Internship selection assignment.

## Objectives

- Run a small open-source language model locally.
- Process educational PDF documents.
- Retrieve relevant information using semantic search.
- Generate answers grounded in the document.
- Display source page numbers.
- Evaluate accuracy, response time, memory usage and hallucinations.

## Technologies Used

- Python 3.12
- Jupyter Notebook
- Ollama
- Llama 3.2 1B
- PyMuPDF
- Sentence Transformers
- FAISS
- NumPy
- Pandas

## Dataset

Document: AICTE Model Curriculum for B.Tech Artificial Intelligence and Data Science.

Source:
https://aicte.gov.in/sites/default/files/CS%20%28AIDS%29.pdf

The document contains 157 pages.

## Current Progress

Completed:
- PDF text extraction
- Text chunking
- Generation of 449 text chunks
- Sentence embeddings
- FAISS vector indexing
- Semantic retrieval with source page numbers
- Local Ollama and Llama 3.2 1B setup

In Progress:
- Integrating FAISS retrieval with Ollama
- Building the question-answering interface
- Testing answer quality
- Measuring response time and memory usage
- Comparing retrieval configurations

## How the System Works

1. Extract text from the PDF.
2. Divide text into smaller chunks.
3. Convert chunks into embeddings.
4. Store embeddings in a FAISS index.
5. Convert the user's question into an embedding.
6. Retrieve relevant PDF passages.
7. Pass the retrieved context to the local language model.
8. Generate an answer with supporting source pages.

Steps 7 and 8 are currently under development.

## Installation

Install the required Python libraries:

```bash
pip install pymupdf sentence-transformers faiss-cpu numpy pandas psutil ollama gradio
```

Install Ollama:

https://ollama.com/download

Download the local language model:

```bash
ollama pull llama3.2:1b
```

Test the model:

```bash
ollama run llama3.2:1b
```

## Running the Project

The project is currently being developed in Jupyter Notebook.

The runnable application and detailed setup instructions will be added after integration is completed.

## Evaluation Plan

The assistant will be evaluated using:

- 10 easy questions
- 10 difficult questions
- 5 questions whose answers are absent from the document

Metrics:
- Answer accuracy
- Average response time
- Memory usage
- Hallucination rate

A before-and-after comparison will also be conducted.

## Limitations

- Answer generation is not yet integrated with PDF retrieval.
- Retrieval quality requires further evaluation.
- Small language models may produce incomplete or incorrect answers.
- Performance depends on available laptop resources.

## AI Tools Disclosure

Microsoft Copilot was used for development guidance,
debugging assistance, and documentation support.

The implementation and evaluation are being developed and tested locally.

## Author

Sushila Singh

B.Tech Robotics and Artificial intelligence

Faridabad, Haryana, India
