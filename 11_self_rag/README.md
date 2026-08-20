# Overview
Self-RAG (Self-Reflective Retrieval-Augmented Generation) is an AI framework that enhances standard RAG by allowing a language model to evaluate its own outputs, search for external information only when necessary, and correct its mistakes.

## How Self-RAG Works
Instead of blindly trusting the outputs or retrieving documents for every query, Self-RAG uses special introspective markers called `reflection tokens`. The model goes through a cyclical workflow:

- **Adaptive Retrieval:** The model first assesses if external knowledge is required. For example, if you ask for the capital of France, it might skip retrieval and answer from memory. If it needs context, it triggers a search.
- **Document Critique**: Once documents are retrieved, the model evaluates if the information is relevant and supports the query.
- **Generation:** The model drafts a response while assessing if the generated text is actually based on the retrieved evidence.
- **Overall Assessment:** Finally, it evaluates the overall usefulness and factuality of the output, repeating the loop or adjusting if the quality falls short.

![alt text](<Screenshot 2026-06-10 065955.png>)

## Types of Reflection Tokens

### Retrieval Decision Tokens: 
It suggests whether the current query can be answered confidently using its own knowledge base gained during training or the LLM requires to extract external, factual information from knowledge base. There are two types of Retrieval Tokens i.e [Retrieve] and [No Retrieval].

### Critique Quality Tokens: 
It indicates the relevance, supportiveness and usefulness of the retrieved information. Some of the Critique Quality Tokens are [ISREL] , [ISSUP] and [ISUSE].


Source: https://towardsdev.com/built-with-langgraph-21-self-rag-381ab952da6b