# Challenges with traditional RAG

RAG works by combining two key components: `a retriever and a generator`. The retriever searches a large corpus of documents to find relevant information based on the input query. These retrieved documents are then fed into the generator, which uses this external knowledge to produce more informed and accurate responses. By leveraging up-to-date and specific information from external sources, RAG aims to overcome the limitations of relying solely on the model’s internal knowledge.

Despite its advantages. One of the main issues is retrieval errors, where the retriever selects documents that are irrelevant or incorrect. These errors can lead to the propagation of misinformation in the generated content. Another significant challenge is hallucination, where the AI model generates content that is factually incorrect or misleading, even when based on retrieved documents.

# What is CRAG?

Self-Corrective Retrieval-Augmented Generation (CRAG) introduces a self-correction mechanism to address the limitations of RAG, particularly the issues of retrieval errors and hallucinations. This is achieved through a series of corrective actions that assess the relevance and reliability of the retrieved documents, filter out irrelevant or inaccurate information, and incorporate additional external knowledge when necessary.

![](https://miro.medium.com/v2/resize:fit:720/format:webp/1*5WHFLp6wykAoByFhsOxqlg.png)

## Input and Initial Retrieval
The process begins with an input `query (X)`. The retriever component of CRAG searches a predefined knowledge corpus C to find the top K relevant documents `D = \{d_1, d_2, …, d_k\}` . These documents are selected based on their relevance to the input query, providing a broad range of potential information sources.

![](https://miro.medium.com/v2/resize:fit:720/format:webp/1*5Z17PkwnmJVRAC1JUisn_w.png)

## Retrieval Evaluator
Once the initial documents are retrieved, the retrieval evaluator assesses the relevance and quality of each document concerning the input query. This evaluator, often a fine-tuned language model, assigns a relevance score to each document. These scores are used to determine the overall quality of the retrieved information.

## Action Trigger
Based on the relevance scores from the retrieval evaluator, the system triggers one of three actions:

    • Correct: If at least one document has a high relevance score, indicating it is relevant and accurate,.
    • Incorrect: If all documents have low relevance scores, indicating they are irrelevant or incorrect,.
    • Ambiguous: If the relevance scores are intermediate, indicating uncertainty about the overall quality,.

### Knowledge Refinement (if Correct)
When the documents are deemed correct, a knowledge-refinement process is applied. This involves:

    1. Decomposition: Breaking down each document into smaller, fine-grained knowledge strips.
    2. Filtering: The retrieval evaluator re-assesses each strip, filtering out irrelevant or redundant information.
    3. Recomposition: The filtered, high-quality knowledge strips are recomposed to form a coherent and precise knowledge base.

### Web Search (if Incorrect)
If the documents are deemed incorrect, a web search is conducted to retrieve additional relevant information from the internet. This involves:

    1. Query Rewriting: The input query is rewritten into search-friendly keywords, often using a language model like ChatGPT.
    2. Web Retrieval: A search engine API retrieves relevant web pages based on the rewritten query.
    3. Content Extraction: The content of these web pages is extracted and refined using the same decomposition, filtering, and recomposition process as in knowledge refinement.

### Combining Knowledge (if Ambiguous)
When the system is uncertain (ambiguous), it combines both internal knowledge (from the initial retrieval) and external knowledge (from the web search). This hybrid approach ensures a broader and more reliable information base.

    1. Internal Knowledge: Refined from the initial retrieval process.
    2. External Knowledge: Gathered and refined from the web search.

## Generation
Finally, the generator component uses the input query X and the optimized knowledge k (derived from the correct, incorrect, or ambiguous actions) to produce the final output Y . This output is now informed by the most relevant and accurate information available, significantly enhancing the reliability and accuracy of the AI-generated content.

Sources:
https://ai.plainenglish.io/built-with-langgraph-20-c-rag-agent-e77ace2b2499