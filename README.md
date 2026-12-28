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
## Evaluation Results

The AI assistant was evaluated using 25 questions.

| Metric | Result |
|---|---|
| Total Questions | 25 |
| Average Response Time | 16.13 seconds |
| Average Python Memory Usage | 177.64 MB |
| Accuracy | Pending verification |
| Hallucination Rate | Pending verification |

Note: Memory usage represents the Python process only,
not the Ollama model.

## Limitations

- ## Limitations

- The assistant may fail to retrieve relevant information from the PDF.
- Llama 3.2 1B may generate incomplete or inaccurate answers.
- Some questions may receive "Answer not available" even when related information exists in the document.
- Response time depends on laptop hardware and available memory.
- The current memory measurement covers only the Python process, not Ollama.
- Accuracy and hallucination rates are still under evaluation.

## Future Improvements

- Improve text chunking to avoid splitting words.
- Optimize memory usage for laptops with 8 GB RAM.
- Improve retrieval accuracy and reduce hallucinations.
- Add a user-friendly Gradio interface.
- Compare different retrieval settings to improve performance.

## AI Tools Disclosure

Microsoft Copilot was used for development guidance,
debugging assistance, and documentation support.

The implementation and evaluation are being developed and tested locally.

## Author

Sushila Singh

B.Tech Robotics and Artificial intelligence

Faridabad, Haryana, India
