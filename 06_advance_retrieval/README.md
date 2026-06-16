# Contextually Compressed RAG
The idea is simple: Instead of passing entire documents to the Language Model (LLM), it removes irrelevant noise, reducing token costs and preventing LLM hallucinations. “Compressing” here refers to both compressing the contents of an individual document and filtering out documents wholesale.

## How it works
`Simple RAG`

![simple rag](https://miro.medium.com/v2/resize:fit:720/format:webp/1*mRAVUn-KM94OKe5Yy0K9CA.png)

`contextually compressed RAG`

![contextually compressed RAG](https://miro.medium.com/v2/resize:fit:720/format:webp/0*KXV2naD6QGiWbFLb)

In a standard RAG pipeline, the system might pull in chunks of text that contain valuable answers but are surrounded by "fluff" or unrelated topics. Contextual compression intervenes right after the initial retrieval step.

The process typically involves two main components:
- **Base Retriever:** Fetches a large number of potentially relevant documents to ensure high recall.
- **Document Compressor:** Evaluates these retrieved documents in the context of the user's specific query and compresses them.

https://medium.com/@SrGrace_/contextual-compression-langchain-llamaindex-7675c8d1f9eb


# Parent Document Retrieval
In “Parent Document Retrieval” or “Sentence Window Retrieval”, we divide the original documents into relatively small chunks, embed each one, and store them in a vector database. Using such small chunks (a sentence or a couple of sentences) helps the embedding models to better reflect their meaning.
Then, at retrieval time, we do not return the most similar chunk as found by the vector database only, but also its surrounding context (chunks) in the original document. That way, the LLM will have a broader context.

![alt text](download.png)

## Smaller vs. larger chunks?
A smaller chunk size means the embeddings are more precise, while a larger chunk size means that the embeddings may be more general (provide more context), but can miss details.

- Smaller chunks offer high precision in retrieval, matching specific details of user queries with targeted, relevant content. This minimizes the noise and irrelevant information, enhancing the accuracy of responses.
- Larger chunks provide a comprehensive context, necessary for queries that demand a broader understanding or are inherently complex. These chunks, while less precise, can deliver richer insights by covering a wider scope of information.

### The Dilemma
- The primary challenge in RAG systems is balancing the need for detailed, specific information (smaller chunks) against the requirement for broader contextual understanding (larger chunks). Choosing the optimal chunk size influences the system’s performance in terms of precision and comprehensiveness of the generated responses.

## Role of Parent Document Retrievers (PDR)
- **Addressing the Balance:**

    - PDRs are designed to navigate this challenge effectively. They utilize a two-tier retrieval strategy:
        - `First Tier:` Focuses on retrieving smaller, more precise chunks that directly address the specifics of a query. This ensures that responses are relevant and to the point.
        - `Second Tier:` Once relevant chunks are identified, the system retrieves the larger parent documents from which these chunks are derived. This step provides additional context and depth, enriching the response with a broader perspective that supports the detailed information.

- **Strategic Integration:**

    - By integrating both precise and contextual data retrieval, PDRs enhance the RAG system's ability to produce well-rounded and accurate responses. They enable the system to handle varied query complexities by adjusting the focus between detail and breadth dynamically.


# Self Query Retriever
It automatically constructs structured queries from natural language inputs. This allows it to retrieve the most relevant information from a vector store using `metadata filtering` and `semantic search`.

It enhances RAG-based applications by:

- Understanding complex queries using an LLM.
- Automatically filtering results based on metadata.
- Improving retrieval precision without requiring explicit search filters.

## How a Self-Query Retriever Works

### 1. User Input (Natural Language Query)
The user provides a free-text query.

`Example:`
```
Find all sci-fi movies released between 1990 and 2005 directed by Christopher Nolan.
```

### 2. Query Parsing (LLM-Based Query Construction)
- The Self-Query Retriever understands the intent behind the query using an LLM `(e.g., Gemini, GPT-4)`.
- It extracts metadata constraints `(like “sci-fi,” “1990–2005,” “Christopher Nolan”)`.
- It generates a `structured query` that includes `filters` for better retrieval.

*Example structured query:*

```bash
{
  "genre": "science fiction",
  "year": { "$gte": 1990, "$lte": 2005 },
  "director": "Christopher Nolan"
}
```

### 3. Query Execution (Vector Search + Metadata Filtering)
- The structured query is sent to a `vector store (e.g., FAISS, Chroma, Pinecone)`.
- The retriever uses `semantic similarity search` to fetch relevant documents.
- `Metadata filtering` further refines results.

### 4. Response Generation (LLM Processing & Output Formatting)
- The retrieved documents are passed to the `LLM (e.g., Gemini, GPT-4)` for response generation.
- The LLM synthesizes the most relevant information and returns an answer.

## Why Use a Self-Query Retriever in RAG?
- **Handles complex queries:** Automatically converts free-text queries into structured filters.
- **Improves precision:** Reduces irrelevant search results by applying metadata constraints.
- **Automates query formulation:** No need for users to manually define filters.
- **Optimized for structured data:** Works well in datasets with rich metadata (e.g., movie databases, research papers).

# Multi-Query Retriever 
User asked a question and he asked it like *Human*. The problem is that Simple RAG expects users to think like documentation writers.

`Standard RAG has a fundamental flaw: it only looks at your question from ONE angle.`

Multi-Query RAG generates multiple variations of the user's query using an LLM, then searches with ALL variations and merges the results. Instead of searching with one query, you search with 3-5 different phrasings of the same question.

Multi-Query RAG leverages the language understanding capabilities of LLMs to automatically rephrase questions, capturing:

- Different vocabulary (synonyms, technical terms)
- Different perspectives (user vs. expert viewpoints)
- Different specificity levels (broad vs. narrow)
- Different structures (questions vs. statements)

## How It Works
- **Query Generation:** The system passes your original query to an LLM, which is instructed to generate several alternative queries targeting different facets or synonyms of your request.

- **Batch Retrieval:** Each generated query (and usually the original one) is used to search the vector database independently.

- **Deduplication:** The retriever collects the results from all searches, computes the unique union (removing exact duplicates), and compiles a richer, broader set of context documents.

### Example Workflow
Instead of running a single query vector like "How do I stay healthy?", a MultiQueryRetriever might ask the LLM to generate:

    1.  What are the best dietary habits for wellness?
    2. How much exercise should I get a week?
    3. What are effective stress management techniques?
    
It then executes all three, merges the returned documents, and presents them to the LLM answering the question.

![](https://miro.medium.com/v2/resize:fit:2000/format:webp/1*NKSogwLjiLPTtOp7EAynsg.png)