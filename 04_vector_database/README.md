 # Overview

Vector databases store data as **high-dimensional** vector embeddings, capturing semantic meaning and relationships. They utilize specialized indexing techniques like hashing, quantization, and graph-based methods to enable fast querying and similarity searches.

```
When you query a vector database, instead of asking:

“Find rows where name = ‘John’”

You ask:

“Find the 5 vectors most similar to this query vector”

This is called a nearest neighbor search (specifically, Approximate Nearest Neighbor or ANN search).
```
![](https://miro.medium.com/v2/resize:fit:720/format:webp/0*HbUNctFKp_HRdMeS)

When a user query is initiated whether it is structured and unstructured data, is  first processed through an embedding model. This model is often a complex neural network, translating data into high-dimensional numerical vectors and then the vector database performs operations (**like similarity searches**) to find and retrieve the vectors most similar to the query.

*These vector stores are multi-dimensional spaces which store multi-dimensional embedding vectors.*

![](https://miro.medium.com/v2/resize:fit:720/format:webp/1*UKacqI3ncCja31PrFo3arA.png)


Since the vector database provides approximate results, the main trade-offs we consider are between `accuracy and speed`. The more accurate the result, the slower the query will be. However, a good system can provide ultra-fast search with near-perfect accuracy.

## Vector Store v/s Vector Database
**Vector Store** refers specifically to the core component that holds and indexes vector embeddings. 
**Vector Database** is a complete, enterprise-ready system that wraps around this store, adding critical features like security, metadata management, scalability, and integration with traditional data

### Vector Store
Think of a vector store as the local, in-memory engine or library focused solely on indexing and retrieving numerical representations of your data (embeddings).

`Core Focus:` Simplicity, raw storage, and distance-based similarity search (e.g., Euclidean or Cosine distance).

`Architecture:` Often lightweight and embedded (e.g., FAISS, Chroma).

`Best For:` Small-scale projects, prototypes, or local environments where performance requirements are low and scaling isn't a concern. 

### Vector Database
Think of a vector database as the full-fledged data center. It houses a vector store but operates as an enterprise system that handles complex production environments. 

`Core Focus:` Massive scalability, real-time data synchronization, ACID compliance, and high availability.

`Architecture:` Distributed and serverless solutions built for production (e.g., Pinecone, Milvus, Weaviate).

`Best For:` Large-scale commercial applications requiring user-level security, hybrid search (combining vectors with metadata), and high-throughput querying. 

## Here’s a common pipeline for a vector database:

![](https://www.pinecone.io/_next/image/?url=https%3A%2F%2Fcdn.sanity.io%2Fimages%2Fvr8gru94%2Fproduction%2Fff9ba425d0c78d696372e0a43ce57851b4f1d4b7-1307x233.png&w=1920&q=75)

### Documenting
The `Document` class in `langchain_core.documents` is a core data container used in retrieval-augmented generation (RAG) and document processing workflows. It acts as a standardized wrapper that binds a specific piece of text to its contextual information so the framework can easily parse and process it.

```python
Document(
        id=str(uuid4()),
        page_content=item["text"],
        metadata={"topic": item["topic"], "doc_number": item["doc_number"]},
    )
```
- `page_content`: A string containing the actual text or content of the document.
- `metadata`: A dictionary containing supplementary information about the content (e.g., source URL, page number, author, or creation date).

While you will usually generate Document objects automatically using LangChain Document Loaders (like `PyPDFLoader` or `WebBaseLoader`), you can manually instantiate one as follows:

You can manually create a Document by passing `page_content` and optional `metadata dictionaries`, as detailed in the referenced documentation.

### Indexing
The vector database indexes vectors using an algorithm such as PQ, IVF, or HNSW. This step maps the vectors to a data structure that will enable faster searching.

#### IVF: Inverted File Index
The core idea is clustering. You run k-means on your embeddings to find k cluster centers. Then you assign each embedding to its nearest cluster.

You have 1 million text embeddings. You run k-means with k=1000 clusters. The algorithm finds 1000 cluster centers in the 384-dimensional space. Each of your 1 million embeddings gets assigned to its closest cluster center. On average, each cluster contains about 1000 embeddings.

Instead of comparing to 1 million embeddings, you compare to 1000. That’s a 1000x speedup.

*But here’s the catch:* sometimes the true nearest neighbor is in a different cluster. Your query is at the boundary of one cluster but the closest vector is in the adjacent cluster.

*The solution:* search multiple clusters. Instead of searching just the nearest cluster, search the nearest 10 clusters. Now you compare to 10,000 embeddings instead of 1 million. Still 100x faster, and you almost always find the true neighbors.


#### HNSW: Hierarchical Navigable Small World
Instead of clustering, it builds a graph. Each vector is a node in the graph. You add edges from each vector to its nearest neighbors. The result is a navigable graph where nearby vectors are connected.

Searching is greedy: start at a random node, look at its neighbors, move to the closest neighbor, repeat until you can’t improve.

**The hierarchical part:**
A simple greedy search can get stuck in local minima. You might reach a point where all neighbors are farther from the query, but there’s actually a closer vector elsewhere.

HNSW solves this with layers. At the top layer, vectors are sparse (fewer edges). This layer quickly narrows to the right region. Then you descend to lower, denser layers for precision.

Think of it like zooming. You start zoomed out to find the right region, then zoom in for detail.

```
Building is slower than IVF. For 1 million embeddings with 384 dimensions, building an HNSW index takes 10–20 minutes. This is the main downside.
```

