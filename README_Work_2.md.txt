# LLM Zoomcamp 2026 — Homework 2: Vector Search

This repository contains my solution for Homework 2 of the LLM Zoomcamp 2026 by DataTalks.Club.

## Homework topic

The homework focuses on vector search, embeddings, semantic similarity, text search, and hybrid search.

The goal is to understand how documents and queries can be represented as vectors and how those vectors can be used to retrieve semantically relevant content.

## Main file

* `homework_02_vector_search.ipynb`

## Homework workflow

The notebook covers the following steps:

1. Setting up the embedding model.
2. Encoding a query into a vector.
3. Loading the LLM Zoomcamp lesson documents from GitHub.
4. Computing cosine similarity between a query and a document.
5. Splitting lesson documents into overlapping chunks.
6. Creating embeddings for all chunks.
7. Performing vector search manually with NumPy.
8. Using `minsearch.VectorSearch`.
9. Comparing text search and vector search.
10. Combining both approaches with hybrid search using Reciprocal Rank Fusion.

## Homework answers

| Question | Answer                                               |
| -------- | ---------------------------------------------------- |
| Q1       | -0.02                                                |
| Q2       | 0.37                                                 |
| Q3       | `02-vector-search/lessons/07-sqlitesearch-vector.md` |
| Q4       | `04-evaluation/lessons/05-search-metrics.md`         |
| Q5       | `02-vector-search/lessons/08-pgvector.md`            |
| Q6       | `01-agentic-rag/lessons/13-function-calling.md`      |

## Tools and libraries used

* Python 3.11
* Jupyter Notebook
* VS Code
* uv
* NumPy
* minsearch
* gitsource
* onnxruntime
* tokenizers
* Hugging Face Hub

## Summary

In this homework, I implemented different retrieval approaches over the LLM Zoomcamp lesson files.

First, I generated an embedding for a query and inspected the resulting vector. Then, I computed cosine similarity between the query and a specific lesson document.

After that, I split the documents into overlapping chunks and created embeddings for each chunk. I used these embeddings to perform vector search manually with NumPy and then repeated the search using `minsearch.VectorSearch`.

Finally, I compared vector search against text search and combined both approaches using hybrid search with Reciprocal Rank Fusion.

## Notes

This repository does not include any `.env` file or private credentials.

The notebook is intended to be reproducible from top to bottom.
