# EX4 - BGE Reranking Results

## Aim
To evaluate whether BGE cross-encoder reranking improves retrieval quality
in a hybrid RAG pipeline.

## Dataset
- Dataset: RealAppliance
- Domain: Home Appliances - Air Fryers
- English manuals selected: 5
- Extracted pages: 79
- Chunking: SentenceSplitter
- Chunk size: 256
- Chunk overlap: 40
- Reranker: BAAI/bge-reranker-base

## Retrieval Methods
1. Hybrid retrieval using BM25 and dense retrieval with RRF fusion.
2. BGE cross-encoder reranking of the hybrid candidate pool.

## NDCG@5 Results

| Question                                        |   Hybrid NDCG@5 |   BGE NDCG@5 |   Improvement |
|:------------------------------------------------|----------------:|-------------:|--------------:|
| How should I clean the air fryer after cooking? |          0.2372 |       1      |        0.7628 |
| How should I clean stubborn stains?             |          1      |       0.6309 |       -0.3691 |
| What is the rated power consumption?            |          0      |       0      |        0      |
| What is the warranty period?                    |          0      |       0      |        0      |

## Average Performance

| Metric | Value |
|---|---:|
| Average Hybrid NDCG@5 | 0.3093 |
| Average BGE NDCG@5 | 0.4077 |
| Absolute improvement | 0.0984 |
| Relative improvement | 31.82% |

## Answer Quality Comparison

| Question                                        | Hybrid Answer                                                                                                                                                       | BGE Reranked Answer                                                                                 |
|:------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------|
| How should I clean the air fryer after cooking? | Not available                                                                                                                                                       | 2.                                                                                                  |
| How should I clean stubborn stains?             | What is the name of the appliance that is not a deep fryer?                                                                                                         | NOTE: Do not use nonstick cooking spray as they can impact the performance of the nonstick surface. |
| What is the rated power consumption?            | The manufacturer's warranty only covers manufacturing defects and domestic use. Damage caused by failure to follow the instructions is not covered by the warranty. | Contact Information                                                                                 |
| What is the warranty period?                    | Register your product                                                                                                                                               | Warranty                                                                                            |

## Observations

- BGE reranking changed the ranking of retrieved chunks.
- Average NDCG@5 changed from 0.3093 to 0.4077.
- The relative improvement was 31.82%.
- Performance varied across the four evaluation questions.
- Generated answers must be manually checked against the source manuals.

## Limitations

1. Only five English air fryer manuals were evaluated.
2. Only four evaluation questions were used.
3. Relevance used manually written reference phrases and exact matching.
4. Reranking was limited to the hybrid retrieval candidate pool.
5. Generated answers require manual factual validation.

## Answer Quality Observation

The generated answers were not consistently relevant or factually useful. Some outputs were unrelated to the question or incomplete. Therefore, the retrieval NDCG improvement must not be interpreted as proof of improved answer quality.

## Conclusion

BGE reranking improved the average NDCG@5 in this experiment.
However, the improvement was not consistent across all questions.
A larger evaluation set and manual answer-quality assessment are
needed before drawing broader conclusions.