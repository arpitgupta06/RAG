# Overview
RAG-Fusion is an advanced Retrieval-Augmented Generation methodology that bypasses the limitations of single-query searches. It uses an LLM to generate multiple query variations from a user prompt, retrieves documents for each via vector search, and merges the results using Reciprocal Rank Fusion (RRF) for highly accurate answers.

## Limitations of RAG
- RAG relies on external knowledge and can produce inaccurate results due to incorrect information.

- Fetching data from external resources can raise privacy and safety concerns about sensitive data; however, using document-level access, where access to particular documents can be restricted.

- The current search technologies, like retrieval-based lexical and vector search technologies, constrain the RAG model.

- No doubt, humans are not efficient in writing what they require into search engines, and typos, vague queries, and limited vocabulary lead to missing the vast reservoir of information that lies beyond the top results.

- The linear paradigm lacks the efficiency to crawl into the depth to understand the nature of human queries. The linear method cannot capture complex user queries, leading to inefficient search results.

## Presenting RAG Fusion
It overcomes the challenges by generating multiple user queries and ranking the results using strategies like Reciprocal Rank Fusion. The improvised technique bridges the gap between user queries and their intended meaning.
It aims to organize the search results in a unified ranking, improving the accuracy of relevant information.

![](<Screenshot 2026-06-05 112405.png>)

## How the Pipeline Works
- **Query Generation:** The system takes your original prompt and uses an LLM to generate multiple related queries or different perspectives on the intent.

- **Vector Search:** It casts a wider net by running vector or hybrid searches across your document space (using tools like ChromaDB or Milvus) for each generated query.

- **Reciprocal Rank Fusion (RRF):** Instead of arbitrary scoring, RRF ignores raw scores and aggregates document ranks. Documents appearing near the top of multiple search result lists are boosted to the top of a single, unified list.

- **Output Generation:** The finalized, highly relevant re-ranked context is passed back to the LLM to synthesize a natural language response

### RRF (Reciprocal Rank Fusion)
Reciprocal Rank Fusion is a rank aggregation method that combines rankings from multiple sources into a single, unified ranking.

**The RRF Formula**
```
RRF(d) = Σ(r ∈ R) 1 / (k + r(d))
```
Where:
- d is a document
- R is the set of rankers (retrievers)
- k is a constant (typically 60)
- r(d) is the rank of document d in ranker r

#### How RRF Works in RAG
1. **User Query:** The process begins when a user inputs a question or query.

2. **Multiple Retrievers:** The query is sent to multiple retrievers. These could be different retrieval models (e.g., dense, sparse, hybrid).

3. **Individual Rankings:** Each retriever produces its own ranking of relevant documents.

4. **RRF Fusion:** The rankings from all retrievers are combined using the RRF formula.

5. **Final Ranking:** A unified ranking is produced based on the RRF scores.

6. **Generation:** The generative model uses the top-ranked documents to produce the final answer.

#### The Mystery of k = 60

One aspect of RRF that often raises questions is the choice of k = 60. While this value isn’t set in stone, it’s commonly used due to several factors:

1. **Empirical Performance**

Studies have shown that k = 60 performs well across various datasets and retrieval tasks.

2. **Balancing Influence**

It provides a good balance between the influence of top-ranked and lower-ranked items. For example:
- For rank 1: 1/(1+60) ≈ 0.0164
- For rank 10: 1/(10+60) ≈ 0.0143
- For rank 100: 1/(100+60) ≈ 0.00625

3. **Effective Tie-Breaking**

k = 60 helps break ties effectively, especially for lower-ranked items where small differences in the original rankings might not be significant.

4. **Robustness**

This value has shown to be robust across different types of retrieval systems and data distributions.