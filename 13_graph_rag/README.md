# Overview
For example, consider this question: “What name was given to the son of the man who defeated the usurper Allectus?”

A baseline RAG would generally follow these steps to answer this question:

* Identify the Man: Determine who defeated Allectus.
* Research the Man’s Son: Look up information about this person’s family, specifically his son.
* Find the Name: Identify the name of the son.

The challenge usually arises at the first step because a baseline RAG retrieves text based on semantic similarity, not directly answering complex queries where specific details may not be explicitly mentioned in the dataset.

To address such challenges, Microsoft Research introduced GraphRAG which augments RAG retrieval and generation with knowledge graphs.

## What is GraphRAG and How Does It Work?
GraphRAG enhances RAG by incorporating knowledge graphs (KGs). Knowledge graphs are data structures that store and link related or unrelated data based on their relationships.
A GraphRAG pipeline usually consists of two fundamental processes: `indexing` and `querying`.

![](https://miro.medium.com/v2/resize:fit:1100/format:webp/0*CFrSdpijjpq7HD3h.png)

### Indexing

- `Text Unit Segmentation:` The entire input corpus is divided into multiple text units (text chunks). These chunks are the smallest analyzable units and can be paragraphs, sentences, or other logical units. By segmenting long documents into smaller chunks, we can extract and preserve more detailed information about this input data.

- `Entity, Relationship, and Claims Extraction:` GraphRAG uses LLMs to identify and extract all entities (names of people, places, organizations, etc.), relationships between them, and key claims expressed in the text from each text unit. We will use this extracted information to construct an initial knowledge graph.

- `Hierarchical Clustering:` GraphRAG uses the Leiden technique to perform hierarchical clustering on the initial knowledge graphs. Leiden is a community detection algorithm that can effectively discover community structures within the graph. Entities in each cluster are assigned to different communities for more in-depth analysis.

```
Note: A community is a group of nodes within the graph that are densely connected to each other but sparsely connected to other dense groups in the network.
```

- `Community Summary Generation:` GraphRAG generates summaries for each community and its members using a bottom-up approach. These summaries include the main entities within the community, their relationships, and key claims. This step gives an overview of the entire dataset and provides useful contextual information for subsequent queries.
Press enter or click to view image in full size


Sources: 
- https://medium.com/@zilliz_learn/graphrag-explained-enhancing-rag-with-knowledge-graphs-3312065f99e1
- https://neo4j.com/blog/genai/what-is-graphrag/
- https://memgraph.com/docs/ai-ecosystem/graph-rag 
