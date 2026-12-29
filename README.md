# Product Manual and Troubleshooting Assistant

A Retrieval-Augmented Generation (RAG) lab project using product manuals for home appliances, with air fryers as the initial product category.

## Project Scope

This repository contains six experiments that progressively improve a product-manual question-answering pipeline.

| Experiment | Objective | Course Outcome |
|---|---|---|
| EX1 | Build Naive RAG with LlamaIndex and document observed failure cases | CO1 |
| EX2 | Compare three chunking strategies using context recall | CO1 |
| EX3 | Implement hybrid retrieval (BM25 + dense) with Reciprocal Rank Fusion (RRF), and measure NDCG lift | CO2 |
| EX4 | Add a Cohere or BGE reranker and evaluate retrieval/answer-quality changes | CO2 |
| EX5 | Build a knowledge graph using Neo4j and an LLM extractor over a small corpus | CO3 |
| EX6 | Compare GraphRAG with Naive RAG on multi-hop questions | CO3 |

## Environment

- Python and Jupyter Notebook
- LlamaIndex
- Hugging Face embeddings: `sentence-transformers/all-MiniLM-L6-v2`
- Local language model: `google/flan-t5-base`
- Product domain: home-appliance manuals (air fryers)

## Repository Structure

```text
Product-Manual-Troubleshooting-RAG/
├── notebooks/
│   ├── EX1_Naive_RAG.ipynb
│   ├── EX2_Chunking_Comparison.ipynb
│   ├── EX3_Hybrid_Retrieval_RRF.ipynb
│   ├── EX4_BGE_Reranking.ipynb
│   └── README.md
├── docs/
│   ├── EX1_Results.md
│   ├── EX2_Results.md
│   ├── EX3_Results.md
│   └── EX4_Results.md
└── README.md
```

Each experiment notebook and its results report are added as the experiment is completed.

## Dataset

The experiments use the RealAppliance manual collection. The source dataset is kept outside this repository; do not commit the full PDF collection, model cache, credentials, or other large/private files.

## Reproducibility Notes

Record actual package versions, dataset selection, chunk settings, retrieval settings, test questions, retrieved evidence, generated answers, and measured metrics in each notebook. Do not invent or estimate experimental results.

## Experiment Status

- [x] EX1 baseline implementation and failure analysis completed.
- [x] EX1 notebook uploaded to `notebooks/EX1_Naive_RAG.ipynb`.
- [x] EX2 chunking comparison notebook uploaded; fixed-size, sentence-based and semantic chunking evaluated.
- [x] EX3 hybrid retrieval with RRF and NDCG@5 comparison.
- [x] EX4 BGE reranking implementation and NDCG@5 evaluation.
- [x] EX4 notebook uploaded to `notebooks/EX4_BGE_Reranking.ipynb`.
- [x] EX4 results report uploaded to `docs/EX4_Results.md`.
- [ ] EX5 knowledge graph.
- [ ] EX6 GraphRAG comparison.
