# Overview
Retrieval is the first major operational phase after a user submits a query. It acts as a bridge between the initial user input and the final response generation.

## The Position of Retrieval in the Pipeline

- **User Input:** The user submits a question or prompt.

- **Query Processing:** The system often converts the query into a numerical format called an embedding.

- **Retrieval:** The system searches an external knowledge base (often a vector database) to identify and fetch the most relevant documents or "chunks" of data based on the query.

- **Augmentation:** The retrieved information is combined (concatenated) with the original user query to create an augmented prompt.

- **Generation:** This augmented prompt is sent to the Large Language Model (LLM), which uses the added context to generate a factually grounded response.

```
A vector store is fundamentally designed to do two things: store vectorized data (embeddings) and retrieve them based on semantic similarity.

Retrieval is the primary purpose and core function of a vector store. But vector store perform basic level of Retrieval; for that we need to use Advanced Retrieval Components.
```
![](image.png)

## Similarity Search
Similarity search is the process of finding data items that are most similar to a given query — not by exact keyword matching, but by comparing their intrinsic characteristics. In the context of RAG and LLMs, this typically means comparing vector embeddings in a high-dimensional space.

**How It Works**
- *Embed* — Both the query and all documents are converted into vector embeddings by an embedding model (e.g., OpenAI text-embedding-3, Cohere, etc.)

- *Index* — Document vectors are stored and indexed in a vector database (FAISS, Pinecone, Weaviate, Chroma)

- *Search* — Given a query vector, the system finds the k nearest neighbor (k-NN) vectors in the database

- *Return* — The top-k most similar chunks are retrieved and passed to the LLM as context.

**Distance Metrics**
The "similarity" is measured using a distance or similarity function:

| Metric             | Best For                                                                                 |
| ------------------ | ---------------------------------------------------------------------------------------- |
| Cosine Similarity  | Text and high-dimensional data; ignores magnitude, focuses on direction technologyadvice |
| Euclidean Distance | Low-dimensional numeric data; straight-line distance technologyadvice                    |
| Dot Product        | Fast approximation; used when embeddings are normalized                                  |
| Jaccard Similarity | Set-based or binary data technologyadvice                                                |


## Similarity Search Threshold
A similarity threshold is a **minimum score cutoff** — documents with a similarity score below this value are discarded even if they are technically the *nearest neighbors*.

**Why It Matters**
Without a threshold, your RAG pipeline blindly returns the top-k results *even if none of them are actually relevant* — this is called the false positive problem. A threshold ensures only genuinely relevant chunks reach the LLM.

**The Precision vs. Recall Trade-off**
- High threshold (e.g., 0.85+) → High precision, low recall — only very confident matches are returned, but you may miss relevant documents

- Low threshold (e.g., 0.50) → High recall, low precision — returns more documents but risks including noise


## MMR (Maximal Marginal Relevance)
Imagine you’re planning a road trip with friends and need to create the ultimate playlist. You ask your friends for suggestions:

- Sam suggests five Taylor Swift songs because he’s a huge fan.
- Mia suggests a mix of pop, rock, and classical songs.
- Joe suggests all the latest trending songs.

You want a playlist that everyone enjoys, but you also don’t want it filled with just Taylor Swift songs. You want it to be **relevant** (songs people like) and **diverse** (a mix of genres and artists).

This is where MMR comes in. It helps you pick songs (or documents) that are:

* `Relevant`: People like them.
* `Diverse`: They’re not repetitive.

In the context of RAG, MMR helps retrieve documents that are not only closely related to the query but also offer a variety of perspectives, reducing redundancy and increasing the richness of the information retrieved.

**Key advantage:** MMR enhances the quality of responses by ensuring that the retrieved documents cover different aspects of the query. This is particularly useful in tasks like summarization or multi-faceted question answering, where diverse information is more valuable than repetitive content.

*How MMR works:*
- Start by selecting the most relevant item (highest score)
- For each remaining item, calculate an MMR score that combines: Its relevance to the query and its dissimilarity to already selected items
- Select the item with the highest MMR score
- Repeat until you have enough results.

```
MMR Score = λ × relevance - (1 - λ) × max_similarity_to_selected
```
The `λ` parameter controls the trade-off, `where λ = 1.0 `is pure `relevance (no diversity)` and `λ = 0.0: pure diversity` (ignore relevance).

```bash
retriever = vectorstore.as_retriever(
        search_type="mmr",
        search_kwargs={"k": 3, "fetch_k": 10, "lambda_mult": lm},)
```

## BM25 (Best Matching 25)
It is a a robust, highly interpretable keyword-based algorithm used in search engines and information retrieval systems to score and rank documents based on their relevance to a given query. It is a massive upgrade over traditional TF-IDF. This algo doesn't need any Embedding model, it works on TF-IDF. `BM25` is used with other retrievers where you combine it with other retrievers because alone it produces the specific result. 

### TF-IDF
Term Frequency-Inverse Document Frequency is a technique used to analyze and understand the importance of words in a document corpus.

`Term Frequency (TF)`
TF measures the frequency of a term within a document. It is calculated as the ratio of the number of times a term occurs in a document to the total number of terms in that document. The goal is to emphasize words that are frequent within a document.

![](https://miro.medium.com/v2/resize:fit:828/format:webp/1*lflj0Cz-X04bM2CKD9-ZTg.png)

*Concept:* If the word "pizza" appears frequently in an article about cooking, TF tells us that "pizza" is likely very relevant to that specific text

`​Inverse Document Frequency (IDF)`
This measures how rare or unique a word is across all documents in your corpus. It is calculated as the logarithm of the ratio of the total number of documents to the number of documents containing the term. The goal is to penalize words that are common across all documents. 

![](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*d13YVVFq7YBXvbDkHaihQA.png)

*Concept:* Naturally common words (like "the," "is," or "and") will appear in almost every document, giving them an IDF close to zero. However, rare, highly specific words (like "margherita") will have a high IDF score.

`Common Use Cases`
- *Search Engine Ranking*: Helping search engines determine which documents are most relevant when you type in a specific query.
- *Keyword Extraction*: Automatically pinpointing the most descriptive and important topics in a long text.
- *Text Classification & Spam Filtering*: Giving AI models numbers they can easily process to categorize documents (e.g., separating spam emails from regular emails)

#### How the Algorithm Works

`1. Term Frequency (TF) Saturation`
In basic TF-IDF, a word appearing 50 times in a document is scored 5 times higher than a word appearing 10 times. BM25 recognizes that a word appearing 50 times does not represent 5 times the relevance. It applies a saturation curve—the more times a query term appears, the less additional value it contributes to the score.

`2. Inverse Document Frequency (IDF)`
BM25 penalizes words that are very common across the entire corpus (e.g., "the," "a," "is") and boosts the significance of rare words (e.g., proper nouns, specific product codes, or medical terms).

`3. Document Length Normalization`
Naive keyword search favors longer documents simply because they contain more words overall. BM25 normalizes document length by comparing the length of the specific document to the average length of all documents in the corpus, preventing longer documents from artificially dominating search results.


## Hybrid and Ensemble Retriever
An ensemble retriever is a framework that combines multiple individual search methods to feed the best possible context into AI models. A hybrid retriever is the specific implementation of this ensemble by blending `semantic (vector)` search with `lexical (keyword)` search to find both conceptually and literally relevant information.

### How the Process Works
- `Keyword Search (Sparse Retrieval):` Uses traditional algorithms like BM25. It looks for exact words and term frequency, making it excellent for specific names, jargon, or serial numbers.
- `Semantic Search (Dense Retrieval):` Uses vector embeddings to understand context and intent. It finds relevant concepts even if the exact keywords do not overlap.
- `Fusion & Reranking:` The system merges the two result lists using algorithms like Reciprocal Rank Fusion (RRF). It assigns higher ranks to documents that perform well in both searches, weeding out irrelevant noise.

### Why Developers Use This
- `Best of Both Worlds:` You do not have to sacrifice exact word matching for conceptual understanding.
- `Better Grounding:` Prevents hallucinations in Retrieval-Augmented Generation (RAG) by ensuring the LLM gets precise facts alongside broader contextual background.
- `Tunable:` Developers can assign weights to either method (e.g., 70% vector, 30% keyword) to customize the search to their specific dataset



