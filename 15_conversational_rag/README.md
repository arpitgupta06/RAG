# Overview
It is an advanced RAG pattern designed to handle multi-turn dialogues and follow-up questions.
Standard RAG treats every question as an isolated event. Conversational RAG, however, maintains chat history and memory so users can ask follow-up questions (like "Can you elaborate on that last point?" or "Who wrote it?") without repeating the full context of their original query.

## Why Standard RAG Fails at Conversation
1. `Turn 1 User:` "Who is the CEO of Apple?"Standard RAG: Searches for "CEO of Apple", finds Tim Cook, and answers correctly.
2. `Turn 2 User:` "When did he take over?"Standard RAG: Generates a vector search for the text "When did he take over?". Because the word "he" has no semantic meaning on its own, the system retrieves completely irrelevant documents about generic business takeovers.

## The Architecture

[ User Query + Chat History ]  --> [ 1. History-Aware Contextualizer ] --> [ 2. Standard Vector DB Search ] --> [ 3. Final LLM Generation ]

### Step 1: The Contextualization Prompt
Before searching the vector database, the pipeline passes the current user query and the chat history to a LLM. It asks the LLM to rephrase the question into a standalone query.

- **Input:** History: [User: Who is the CEO of Apple? AI: Tim Cook] + New Query: "When did he take over?"
- **LLM Rewritten Output:** "`When did Tim Cook take over as CEO of Apple?`"

### Step 2: Pure Semantic Retrieval
The system uses the rewritten standalone query to perform the vector database search. This ensures that the embedding model fetches accurate, highly relevant document chunks

### Step 3: History-Informed Response Generation
Finally, the system feeds the retrieved chunks, the chat history, and the original follow-up question to the main LLM to generate a natural, conversational response.

## How to Manage Conversational Memory
- **Windowed Memory (Buffer Window):** Only pass the last K turns of the conversation (e.g., the last 3 exchanges) to keep the prompt small.
- **Summary Memory:** Use a background LLM process to compress older turns into a running bulleted summary, preserving the core context without the massive token count.
- **Vector Memory (Long-Term):** Store the historical chat logs themselves inside a vector database, retrieving old conversation snippets only if they are semantically relevant to the current topic.

## Key Architectural Components
- `create_history_aware_retriever:` Before retrieving, it takes the chat history + current follow-up question and uses an LLM to reformulate it into a standalone question. That standalone question is then passed to the retriever. 
Like "*When did she take over?*" into fully formed standalone queries like "When did Jane Doe take over as CEO of ACME Corp?" before invoking vector database similarity.

- `create_stuff_documents_chain:` This component handles taking the raw retrieved chunks, wrapping them cleanly inside the {context} parameter of your qa_prompt, and passing the full compilation down to your answering model.

- `RunnableWithMessageHistory:` This wrapper eliminates the manual effort of appending new prompts to array buffers. It automatically isolates, tracks, and extracts conversation blocks matching a provided unique ID configuration (session_id).

- `create_retrieval_chain`: this is a helper function that links retriever to an LLM document generation chain. It invokes the retriever and then passes document to llm and generates the final answer. It returns a dict with two keys — `input` (original question) and `answer` (LLM response). Unlike basic RAG chains that return a plain string, you access the answer with `result["answer"]`.

```
Turn 2 input:
  history: ["What is Transformer?", "It's a neural network architecture..."]
  question: "Who invented it?"
          ↓
  create_history_aware_retriever
          ↓
  LLM reformulates to: "Who invented the Transformer architecture?"
          ↓
  Retriever searches with this clear standalone question
          ↓
  Relevant chunks returned ✅
  ```