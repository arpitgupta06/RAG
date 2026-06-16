# Overview

Embeddings are numeric representations of text. Instead of words and sentences, models operate on vectors, long lists of numbers that capture meaning, not just content.

For example, the words doctor and hospital are closer in meaning than doctor and mountain. An embedding model represents this relationship by placing semantically similar text close together in vector space.

This semantic mapping is why embeddings are essential to RAG. When a user asks a question, RAG doesn’t perform a keyword search. Instead, it retrieves documents whose meanings align closely with the question even if the words don’t match exactly.

## How LLMs Convert Text Into Vectors
After text has been collected and chunked in the RAG workflow, the next crucial step is **creating embeddings**. Embeddings are the numerical representations of each chunk that allow the retriever to find and rank relevant information efficiently. Think of embeddings *as the AI’s way of understanding text in a form it can compare and reason with mathematically*.

![Embedding Visualization](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*nQTkRhR0pHLNVkdkZ2LcKw.png)

## Steps of Embeddings

### Tokenization
Text is first broken into tokens, small units like words or subwords.
The sentence:

How does solar energy work?

might become tokens like
“how”, “does”, “solar”, “energy”, “work”

### Neural Encoding
After the text is broken into tokens, the tokens are fed into a neural network, usually a Transformer. The network works like a series of processing steps, gradually turning simple words into rich meaningful representations.

- **Lower layers:** We can think of these as the grammar and structure layers. They notice things like word order, sentence structure, punctuation, and basic relationships between words. For example, they understand that “dog bites man” is different from “man bites dog.”
- **Higher layers:** These layers focus on meaning and context. They figure out what the sentence is really about, relationships between ideas, and nuances of language. For example, they can recognize that solar energy and renewable power are closely related, even if the words are different.

### Final Vector Generation
After the neural network has processed the text through multiple layers of understanding, it produces a **single vector**, a long list of numbers (such as a 768-dimensional or 1024-dimensional array).

This vector is called the **embedding**, and we can think of it like a compressed numerical fingerprint of the original text. It captures the meaning, context, and relationships learned by the model.

For example, the embeddings for solar energy and renewable power will naturally appear close to each other, even though the words themselves are different. This is exactly how RAG retrieves the right chunks, by comparing these vectors based on meaning, not just keywords

## Distance Metrics: How Models Measure Meaning
Once embeddings are generated, we need a way to compare them. Distance metrics quantify this similarity (or dissimilarity) between vectors, enabling the retrieval of relevant ones.

### Euclidean Distance (L2)
Euclidean Distance calculates the straight-line distance between two points in a vector space. Basically the shortest path between two vectors.

![Euclidean Distance](https://miro.medium.com/v2/resize:fit:640/format:webp/1*x9-NoIoK3EXYj1palgsQ5w.png)

### Manhattan Distance (L1)
Measures the distance between two points, but you can **move only in one axis at a time**. It’s the **sum of absolute differences** along each dimension.

Also called “City block” distance because it’s like walking along city streets, moving only vertically and horizontally.

![Manhattan Distance](https://miro.medium.com/v2/resize:fit:640/format:webp/1*yHrIbu8vOFLiqHWtM9lSxQ.png)

### Dot Product (Similarity)
It measures the similarity between two embedding vectors by calculating the sum of the products of their corresponding components. It outputs a single scalar value: a higher value indicates stronger alignment and similarity, while a value of zero indicates that the vectors are orthogonal means they are completely independent and share no common components. Negative values suggest they are different.

![Dot Product](https://miro.medium.com/v2/resize:fit:640/format:webp/1*uzTKZgh54KO0KRIoVNGsRw.png)

### Cosine Distance
Cosine similarity does not compare magnitudes, it compares the angle between two vectors. Two texts are considered similar if their embeddings point almost in the same direction.
Cosine similarity ranges from:

* 1 → Zero degrees angle so same direction (Identical)
* 0 → 90 Degrees angle, vectors are orthogonal
* -1 → 180 degrees angle so opposite direction (Opposite)

![Cosine Distance](https://miro.medium.com/v2/resize:fit:640/format:webp/1*K__ieR52p77qyNFpo6QrCg.png)

**Why angles instead of distance?**
Because the direction of a vector captures meaning better than length. For example, longer sentences often produce larger embeddings, but that shouldn’t make them more meaningful than shorter ones.

Almost all vector databases use cosine similarity to identify which chunks of text are the closest semantic matches to a given query.

## The Hidden Trade-Off: Why Embedding Dimensions Matter More Than You Think
An embedding is a dense vector — a list of numbers — that represents the semantic meaning of text, image, or audio.

* A 384-dim embedding = 384 floating-point numbers
* A 1536-dim embedding = 1536 floating-point numbers

*More dimensions = more capacity to encode nuance*. 
But… *more dimensions = more cost*.

### Key Factors in Choosing Dimension
- Accuracy vs. Latency: High-dimensional embeddings (e.g., 1024D+) offer better retrieval accuracy by encoding subtle nuances. However, they significantly increase search latency and memory requirements.

- Dataset Size (Overfitting Risk): Too many dimensions with a small dataset lead the model to memorize noise, whereas too few dimensions with a large dataset cannot capture all semantic relationships. A common rule of thumb is to have ~10x more data points than dimensions.

- Curse of Dimensionality: In very high-dimensional spaces (e.g., 1000+), data points tend to become equidistant, making distance metrics (like cosine similarity) less reliable, which hurts clustering and search performance.

- Storage and Memory: High-dimensional embeddings require significantly more RAM/storage. Storing 10 million embeddings in 1024D (32-bit floats) takes ~40GB, while 256D takes ~10GB.

**Recommendation**
- Start with 384D - 768D for standard, balanced performance.
- Use higher (1024D - 1536D+) only if you have large datasets, complex semantic requirements, and no strict latency constraints.
- Use lower (< 256D) for edge devices, real-time apps, or when memory is strictly limited