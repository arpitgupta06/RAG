# Overview
In RAG, the primary focus lies in conducting semantic searches across extensive datasets, which could contain tens of thousands of documents. To perform semantic search, these documents are transformed into vectors, enabling comparison with query vectors using similarity metrics like cosine similarity.

However, during the conversion of documents into vectors, there’s potential for information loss as vectors represent content in a compressed numerical format. Additionally, larger documents often need to be divided into smaller chunks for embedding into vector format, making it challenging to maintain the context across all the smaller parts.

When implementing vector search in RAG, the issue of context loss becomes apparent. This is because we typically only consider the top_k results from the vector search, potentially overlooking relevant information that falls below this cutoff. Consequently, when the LLM receives top_k results as context that may not be entirely relevant to the query, it can lead to poor response quality from the LLM.

The reason why we can’t simply send all search results from vector search to the LLM is twofold:

- **LLM Context Limitation:** LLMs have constraints on how much text can be passed to them, known as the “context window.” While recent advancements have led to larger context windows, such as Antropic’s Cloude with 100K tokens or GPT-4 with 32K tokens, a larger context window doesn’t guarantee more accurate results. Even with a larger window, there’s still a limit to how much information the LLM can effectively process.

- **LLM Recall Performance:** LLM recall refers to the ability of the model to retrieve information from the given context. Research indicates that LLM recall performance can degrade if too many tokens are included in the context window. Therefore, simply stuffing more information into the context window isn’t always a viable solution, as it can negatively impact the LLM’s ability to recall relevant information.

## What is fix ?
As part of refining RAG implementation, one crucial step is `re-ranking.`

A re-ranking model is a type of model that calculates a matching score for a given query and document pair. This score can then be utilized to rearrange vector search results, ensuring that the most relevant results are prioritized at the top of the list.

![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*q1QQSnNCu-OoN1Ttgh-AVw.png)

In summary, the initial step involves retrieving relevant documents from a large dataset using vector search due to its speed. Once these related documents are obtained, re-ranking is applied to prioritize the most relevant ones at the top. These top-ranked documents, which align closely with the user’s query, are then passed to the LLM to enhance the accuracy and precision of results.

```
Reranking in RAG is slow primarily because it uses complex cross-encoder models that evaluate queries and documents together at runtime, requiring heavy mathematical computations for every single pair
```

- https://www.pinecone.io/learn/series/rag/rerankers/
- https://medium.com/@ashpaklmulani/improve-retrieval-augmented-generation-rag-with-re-ranking-31799c670f8e



