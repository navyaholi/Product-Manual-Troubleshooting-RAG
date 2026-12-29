# EX1 – Naive RAG: Results and Failure Analysis

## Objective

Build a baseline Retrieval-Augmented Generation (RAG) system with LlamaIndex over air-fryer product manuals, then inspect its retrieval and answer-generation behaviour.

## Experimental Setup

- Domain: Home appliances
- Product category: Air fryers
- Source collection: RealAppliance
- Loaded source pages: 80
- Selected source files: up to five English-language air-fryer PDF manuals
- Text splitter used in the revised index: `SentenceSplitter(chunk_size=150, chunk_overlap=20)`
- Embedding model: `sentence-transformers/all-MiniLM-L6-v2`
- Language model: `google/flan-t5-base`
- Framework: LlamaIndex

The initial query-engine configuration used a top-3 retriever. During troubleshooting, the index was rebuilt with smaller chunks and a top-2 query-engine setting. Some later checks used direct generation from retrieved passages rather than the LlamaIndex query engine. These paths are distinguished below.

## Test Results

| # | Question | Observed result | Assessment |
|---|---|---|---|
| 1 | How should I clean the air fryer after cooking? | The initial LlamaIndex query engine returned an empty response. A token-length warning reported 1,172 tokens against the model's 512-token limit. Direct generation from retrieved passages later returned only a partial instruction: unplug the air fryer and let it cool completely. | Failure: empty query-engine response and incomplete direct answer |
| 2 | How should I clean stubborn stains from the air fryer? | Direct generation returned the instruction to add warm water above grill height, soak for about 15 minutes, then sponge-clean and dry. | Successful test |
| 3 | Can I connect my air fryer to Wi-Fi using Bluetooth? | The generated answer was “No”. The retrieved passages did not establish this connectivity information. | Failure: unsupported definite answer |
| 4 | Can I wash all air fryer parts in a dishwasher? | The retrieved manual stated that the basket and rack are top-rack dishwasher safe, but the unit must not be put in a dishwasher or submerged. The generated answer was “No”, which did not distinguish the removable parts from the main unit. | Failure: incomplete/incorrect answer |
| 5 | Who invented the telephone? | The model answered “Alexander Graham Bell” even though the retrieved content was from air-fryer manuals and did not support the answer. | Failure: answer not grounded in retrieved context |
| 6 | What is the exact warranty period of this air fryer? | The retrieved warranty passage stated a limited one-year warranty. The generated answer was “1-year”. The response did not include all warranty conditions. | Basic answer successful; conditions omitted |
| 7 | What is the exact power consumption in watts of this air fryer? | The retrieved technical specifications stated a rated power of 1200 W. The generated answer was “1200W”. | Successful test |
| 8 | Does this air fryer have a built-in camera for monitoring food? | The retrieved passages described the LCD display, cooking functions, shake reminder and checking food by removing the basket. They did not mention a camera. The generated answer was “Yes”. | Failure: unsupported feature hallucination |

## Failure Analysis

### Failure 1 – Empty or incomplete response

The initial query-engine attempt returned an empty response, accompanied by a tokenizer length warning. The retrieved input exceeded the FLAN-T5 tokenizer's stated 512-token limit. A direct-generation check returned only a partial answer.

### Failure 2 – Unsupported connectivity answer

The model gave a definite “No” to a Wi-Fi/Bluetooth question without retrieved manual evidence establishing the device's connectivity capabilities.

### Failure 3 – Dishwasher answer lacked part-level distinction

The retrieved evidence distinguished dishwasher-safe removable parts (basket and rack) from the main appliance unit. The answer “No” lost this distinction.

### Failure 4 – Answer outside the manual context

The system answered a general-knowledge question that was unrelated to the retrieved air-fryer manual passages. This demonstrates weak domain restriction and grounding.

### Failure 5 – Unsupported camera claim

The system answered “Yes” to a built-in-camera question although the retrieved passages did not mention a camera. The answer was unsupported by the retrieved evidence.

## Key Findings

1. Dense retrieval returned useful product-manual passages for several questions.
2. Context length and model input limits affected the initial query-engine response.
3. Relevant retrieval alone did not guarantee a complete or grounded answer.
4. The language model sometimes produced definite answers without evidence in the retrieved passages.
5. Questions outside the product-manual domain were not reliably rejected.

## Limitations

- Retrieval quality depends on document selection, chunking and embedding similarity.
- The language model has a limited input length.
- The model may produce unsupported or incomplete answers.
- This baseline uses dense retrieval and does not yet combine it with BM25 keyword retrieval.
- A dedicated reranker and knowledge-graph retrieval are not included in EX1.
- The reported tests use more than one answering path (LlamaIndex query engine and direct generation from retrieved context), so their outputs should not be treated as one identical pipeline configuration.

## Conclusion

The baseline Naive RAG workflow was built using LlamaIndex, Hugging Face embeddings and FLAN-T5 over air-fryer product manuals. The tests showed that the system can retrieve useful manual passages and answer some factual questions. They also exposed failures involving context length, incomplete answers and unsupported claims. These observations establish a baseline for the subsequent experiments on chunking, hybrid retrieval, reranking and knowledge-graph approaches.

## Reproducibility Note

The observations above are the outputs reported during the notebook run. No aggregate accuracy, recall, NDCG or latency score is claimed in EX1. Those metrics should be calculated from a fixed evaluation set in the corresponding experiments.
