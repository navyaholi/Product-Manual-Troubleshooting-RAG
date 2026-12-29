# EX2 – Diagnose Chunking Issues Using Context Recall

## Objective

Compare fixed-size, sentence-based and semantic chunking on the same air-fryer manual collection, then evaluate retrieval using context recall.

## Dataset and Configuration

- Dataset: RealAppliance product manuals
- Domain: Home appliances – air fryers
- Selected documents: 5 English-language manuals
- Extracted source pages: 79
- Embedding model: `sentence-transformers/all-MiniLM-L6-v2`
- Fixed-size parser: `TokenTextSplitter(chunk_size=256, chunk_overlap=40)`
- Sentence parser: `SentenceSplitter(chunk_size=256, chunk_overlap=40)`
- Semantic parser: `SemanticSplitterNodeParser(buffer_size=1, breakpoint_percentile_threshold=95)`
- Retrieval setting: top 3 chunks per question

## Chunk Statistics

Empty chunks were removed before calculating the cleaned chunk counts.

| Strategy | Cleaned chunks | Average words | Minimum words | Maximum words |
|---|---:|---:|---:|---:|
| Fixed-size | 178 | 111.71 | 2 | 179 |
| Sentence-based | 180 | 105.93 | 2 | 175 |
| Semantic | 172 | 100.45 | 2 | 547 |

## Evaluation Questions

Four questions were used for the comparison:

1. How should I clean the air fryer after cooking?
2. How should I clean stubborn stains?
3. What is the rated power consumption?
4. What is the warranty period?

Ten manually specified reference evidence phrases were checked across the retrieved contexts.

## Context Recall Results

| Strategy | Retrieved reference facts | Total reference facts | Context recall |
|---|---:|---:|---:|
| Fixed-size | 10 | 10 | 1.00 |
| Sentence-based | 10 | 10 | 1.00 |
| Semantic | 10 | 10 | 1.00 |

Each of the four evaluation questions also achieved full phrase-match recall for all three strategies.

## Observations

1. Fixed-size chunking produced 178 non-empty chunks.
2. Sentence-based chunking produced 180 non-empty chunks.
3. Semantic chunking produced 172 non-empty chunks, the fewest of the three.
4. All three strategies achieved a context recall score of 1.00 on this small evaluation set.
5. The largest semantic chunk contained 547 words, which shows that semantic chunk sizes can vary substantially.
6. No strategy demonstrated a recall advantage under the tested questions and top-3 retrieval setting.

## Limitations

- The evaluation used only four questions and ten manually written reference evidence phrases.
- Recall was calculated using normalized exact substring matching, not semantic matching. Paraphrased but relevant evidence may not be counted.
- With only four questions, the results do not establish that the strategies perform equally across the full manual collection.
- Retrieval used top-3 chunks only; other top-k settings were not evaluated.
- This experiment measured retrieved evidence coverage, not generated-answer accuracy, faithfulness, latency or cost.

## Conclusion

The experiment implemented and compared fixed-size, sentence-based and semantic chunking on 79 pages from five English-language air-fryer manuals. All three approaches achieved 1.00 context recall across the four selected questions. Semantic chunking produced the fewest chunks, but also produced the largest maximum chunk size.

Under the current test setup, no chunking strategy showed a higher measured context recall. A larger evaluation set and a more robust evidence-matching method are needed before selecting one strategy as generally better.

## Reproducibility

The corresponding notebook is available at `notebooks/EX2_Chunking_Comparison.ipynb`. The values in this report are the recorded outputs of that notebook; no additional or unmeasured performance metrics are claimed.
