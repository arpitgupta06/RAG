# Overview
Agentic RAG combines the information retrieval of RAG with the autonomy of AI agents. While traditional RAG just searches a database and summarizes the result, Agentic RAG allows the AI to independently decide what to search, use multiple tools, and iterate on its own answers.

In Agentic AI, AI agents are LLMs with three significant characteristics: 

- They have `memory`, both short and long term, which enables them to plan and execute complex tasks. Memory also allows agents to refer to previous tasks and use that data to inform future workflows. Agentic RAG systems use semantic caching to store and refer to previous sets of queries, context and results. 

They are capable of query `routing`, step-by-step `planning` and `decision-making`. Agents use their memory capabilities to retain information and plot an appropriate course of action in response to complex queries and prompts. 

They can perform `tool calling` through APIs. More capable agents can choose which tools to use for the workflow they generate in response to user interactions. 

## How does agentic RAG work?
Agentic RAG works by incorporating one or more types of AI agents into RAG systems. For example, an agentic RAG system might combine multiple information retrieval agents, each specialized in a certain domain or type of data source. One agent queries external databases while another can comb through emails and web results.

Agentic RAG systems can contain one or more types of AI agents, such as:

### Routing agents
Routing agents determine which external knowledge sources and tools are used to address a user query. They process user prompts and identify the RAG pipeline most likely to result in optimal response generation. In a single-agent RAG system, a routing agent chooses which data source to query.

### Query planning agents
Query planning agents are the task managers of the RAG pipeline. They process complex user queries to break them down into step-by-step processes. They submit the resulting subqueries to the other agents in the RAG system, then combine the responses for a cohesive overall response. The process of using one agent to manage other AI models is a type of AI orchestration.

### ReAct agents
`ReAct (reasoning and action)` is an agent framework that creates multiagent systems that can create and then act on step-by-step solutions. They can also identify appropriate tools that can help. Based on the results of each step, ReAct agents can dynamically adjust subsequent stages of the generated workflow.

### Plan-and-execute agents
Plan-and-execute agent frameworks are a progression from ReAct agents. They can execute multistep workflows without calling back to the primary agent, reducing costs and increasing efficiency. And because the planning agent must reason through all the steps needed for a task, completion rates and quality tend to be higher.

## ReAct
ReAct stands for Reasoning and Acting. Unlike simple chain-of-thought prompting, ReAct agents interleave reasoning steps with actions:

- **Think:** The model reflects (“I need to check X”).
- **Act:** It makes API/tool calls (“search Wikipedia for X”).
- **Observe:** It reads the result.
- **Think again:** It reevaluates based on new data.
- **Repeat or conclude.**

### ReAct in Action: Example Flow
Consider the query:
“What hotel hosts Cirque du Soleil’s Mystère, and how many rooms does it have?”

A ReAct-patterned agent might:

- Think: “Search Wikipedia for ‘Mystère Cirque du Soleil’.”
- Act: Invoke search.
- Observe: Identify “Treasure Island Hotel & Casino.”
- Think: “Now get room count.”
- Act: Search again.
- Observe: Find “2,884 rooms.”
- Think: “Answer ready.”
- Respond: Provide answer with reasoning logs

### ReAct Compared to Other Agentic RAG Paradigms
![](https://miro.medium.com/v2/resize:fit:720/format:webp/1*6tQI1lCsrN_OAr3fIVVfPA.png)