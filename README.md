# RAG Pipeline Demo

A from-scratch retrieval-augmented generation pipeline built to explore the design decisions that actually move retrieval quality: hybrid search and MMR re-ranking.

## Why this exists

Most public RAG examples stop at "embed and cosine-similarity search." In practice, retrieval quality depends heavily on combining keyword and dense retrieval, actively reducing redundancy in the retrieved context, and having a way to measure whether changes help or hurt. This project is a small, self-contained testbed for those decisions.

## What it does

Given a document corpus, the pipeline chunks the source documents, indexes them for both keyword search (BM25) and dense vector search, merges results from both, and re-ranks the merged set with Maximal Marginal Relevance (MMR) to reduce near-duplicate context before it reaches the LLM. A small retrieval evaluation script scores the pipeline against a labeled query set so changes can be compared objectively over time.

## Architecture

The pipeline flows through ingestion, chunking, dual indexing (BM25 plus a vector store), hybrid retrieval, MMR re-ranking, context assembly, and finally LLM generation. The stack is Python, LangChain, an embeddings model, a vector store, and a BM25 index.

## Project status

This repository is being built in small, incremental commits rather than one large drop. Check the Issues tab and the linked project board for the current sprint plan and roadmap.

## Getting started

Setup and usage instructions will land alongside the corresponding modules as they are implemented.

## License

MIT, see LICENSE.
