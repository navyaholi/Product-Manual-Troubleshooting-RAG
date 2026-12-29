# EX3 – Hybrid Retrieval Using BM25, Dense Retrieval and RRF

## Objective

Implement BM25 keyword retrieval and dense semantic retrieval, combine their rankings using Reciprocal Rank Fusion (RRF), and compare retrieval ranking quality using NDCG@5.

## Dataset and Configuration

- Dataset: RealAppliance product manuals
- Domain: Home appliances – air fryers
- Selected manuals: 5 English-language air-fryer manuals
- Extracted pages: 79
- Chunking: LlamaIndex `SentenceSplitter(chunk_size=256, chunk_overlap=40)`
- Number of chunks: 181
- Embedding model: `sentence-transformers/all-MiniLM-L6-v2`
- Dense retrieval: top 5
- BM25: `rank-bm25` / `BM25Okapi`, top 10 for fusion
- RRF parameter: (k = 60)
- Hybrid output: top 5
- Evaluation questions: 4

## Retrieval Implementations

### Dense Retrieval

The LlamaIndex vector index uses Hugging Face sentence embeddings to retrieve semantically similar manual chunks.

### BM25 Retrieval

The `rank-bm25` implementation tokenizes lowercased chunk text with a regular expression and ranks chunks using BM25 keyword scores. This avoided the Windows build dependency encountered with the optional `pystemmer` package.

### Reciprocal Rank Fusion

The dense and BM25 rankings are combined by adding reciprocal rank contributions for each chunk:

`RRF_score(d) = 1 / (60 + dense_rank) + 1 / (60 + bm25_rank)`

A contribution is added only for a list in which the document appears. The fused results are sorted by the combined score.

## Evaluation Questions and Reference Evidence

Four questions were used with manually defined reference evidence phrases:

1. How should I clean the air fryer after cooking? (4 evidence phrases)
2. How should I clean stubborn stains? (4 evidence phrases)
3. What is the rated power consumption? (1 evidence phrase)
4. What is the warranty period? (1 evidence phrase)

NDCG relevance for each retrieved chunk was defined as the number of reference evidence phrases matched in that chunk. NDCG@5 was then calculated over the ranked top-five chunks.

## NDCG@5 Results

| Question | Dense NDCG@5 | Hybrid NDCG@5 |
|---|---:|---:|
| How should I clean the air fryer after cooking? | 0.5996 | 0.4204 |
| How should I clean stubborn stains? | 0.6309 | 1.0000 |
| What is the rated power consumption? | 1.0000 | 1.0000 |
| What is the warranty period? | 1.0000 | 1.0000 |
| **Average** | **0.8076** | **0.8551** |

- Absolute NDCG lift: **0.0475**
- Relative NDCG improvement: **5.88%**

Relative improvement was calculated as `(hybrid average - dense average) / dense average × 100`.

## Observations

1. Hybrid retrieval improved NDCG@5 for the stubborn-stains question from 0.6309 to 1.0000.
2. Hybrid retrieval was lower on the general cleaning question (0.4204 versus 0.5996).
3. Dense and hybrid retrieval both scored 1.0000 for rated power and warranty questions.
4. Across the four questions, average NDCG@5 increased from 0.8076 to 0.8551.
5. Results vary by query; hybrid retrieval did not improve every question.

## Limitations

- The evaluation contains only four questions and ten manually defined evidence phrases.
- Tokenization for BM25 uses basic regular-expression splitting and lowercasing.
- The experiment uses a fixed RRF constant of 60.
- Dense retrieval uses top 5 and BM25 supplies top 10 candidates to fusion.
- Relevance is based on exact normalized phrase containment. Paraphrased evidence may not be counted.
- The results measure ranking of retrieved chunks, not generated-answer accuracy, faithfulness, latency or cost.
- Performance should be rechecked on a larger, independently validated question set.

## Conclusion

BM25 keyword retrieval and dense vector retrieval were implemented and combined using Reciprocal Rank Fusion. On the four-question evaluation set, the hybrid method achieved an average NDCG@5 of 0.8551 compared with 0.8076 for dense retrieval, a relative increase of 5.88%.

The hybrid method improved the stubborn-stains query but ranked the general cleaning query worse. Therefore, the result indicates a modest average ranking improvement on this small test set, not a universal advantage for hybrid retrieval.

## Reproducibility

The executable experiment is in `notebooks/EX3_Hybrid_Retrieval_RRF.ipynb`. The reported values are the recorded notebook results. No additional performance metrics are claimed.
