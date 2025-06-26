# 1. Introduction

NLWeb (Natural Language Web) is an open‑source framework that makes it simple to add conversational interfaces—like chatbots—directly into websites. Instead of building two separate systems (one for humans, one for AI), NLWeb uses a single API that speaks [Schema.org](http://schema.org/) so both people and artificial agents understand the same data structure.

Why it’s matters:

- **One API, two audiences:** You don’t need a human‑only endpoint and an AI‑only endpoint—NLWeb unifies them.
- **Model Context Protocol (MCP):** Every NLWeb server also implements the emerging MCP, enabling it to serve both human-facing chat widgets and agent-to-agent calls using the same API (e.g., the single ask method).
- **Standards‑based:** By leveraging [Schema.org](http://schema.org/), your site’s data remains discoverable and compatible with search engines.
- **Community‑driven:** NLWeb is a proof‑of‑concept you can fork, extend, or integrate in any modern web stack.

# 2. **Life of a Chat Query**

The processing of a user’s chat query proceeds through these main stages:

1. **Receive the user query.**
2. **Parallel preprocessing:**
    - Assess query relevance.
    - “Decontextualize” the query using conversation history.
    - Identify any memory updates needed.
    - Optionally take a **Fast Track** path when minimal checks are required.
3. **Data retrieval:** send the (sub)queries to a vector database to fetch matching items.
4. **Result evaluation:** use an LLM to score items, generate descriptive snippets, and filter for high‑scoring entries.
    - Optionally apply post‑processing (e.g., summarization or RAG) before returning.
5. **Return results** to the client in structured format.

![image](https://github.com/user-attachments/assets/4d66b146-6cd5-47d1-a439-b12a135e828a)

# 3. **Core Architecture**

1. **Request Ingestion:** A user query, likely from a custom front-end, the provided static chat UIs (in static/), or an AI agent, hits an endpoint like /ask or /mcp (Model Context Protocol) on the NLWeb Python server.
2. **Configuration Loading:** The system initializes using [config.py](http://config.py/), which loads settings from various YAML files (config_*.yaml such as config_llm.yaml, config_embedding.yaml, config_retrieval.yaml) defining LLM providers, embedding models, retrieval mechanisms, logging, and NLWeb-specific behaviors.
3. **Markup Parsing & Embedding Generation (Ingest & Index):**
    - NLWeb reads [Schema.org/JSON-LD](http://schema.org/JSON-LD), RSS, XML sitemaps, or custom JSONL feeds.
    - Content chunks are streamed through a chosen embedding model (OpenAI, Azure, Anthropic, Gemini, or open models).
    - Embeddings are pushed into a supported vector store (Qdrant, Milvus, Snowflake Cortex, Azure Cognitive Search, etc.).
4. **Pre-Retrieval Processing (code/pre_retrieval):**
    - **Relevance Detection:** Determines if the query is relevant to the website's content or capabilities.
    - **Decontextualization:** If it's a follow-up question, the system attempts to make it a standalone query.
    - **Memory:** Utilizes conversation history (managed by modules like [memory.py](http://memory.py/)) for context.
    - **Query Analysis (analyze_query.py):** Breaks down the query to understand intent and extract key entities. This step heavily relies on prompts defined in site_type.xml and executed by prompt_runner.py.
5. **Retrieval (code/retrieval):**
    - The processed query is used to fetch relevant data items (e.g., product details, articles, recipes) from the configured vector database via similarity search (top-K embedding matches). Different VectorDBClientInterface implementations handle communication with specific databases.
6. **Ranking (code/core/ranking.py):**
    - Retrieved items are ranked based on relevance to the query. This can involve further LLM calls to assess the quality of the match and generate contextual snippets. Prompt assembly wraps retrieved context in a template before sending to the LLM.
7. **Response Generation (code/core/generate_answer.py):**
    - The top-ranked items and the processed query are fed to an LLM (via code/llm wrappers) to synthesize a natural language answer. This is a Retrieval Augmented Generation (RAG)-like process.
8. **Streaming and Output:** The response, potentially including source data and structured information, is streamed back to the client. The [StreamingWrapper.py](http://streamingwrapper.py/) suggests support for real-time responses.

The central orchestration of this process often happens within code/core/baseHandler.py (specifically NLWebHandler), which manages the state and flow through these different modules.

# 4. Control Flow & Programming Model

NLWeb supports **Mixed‑Mode Programming**, blending traditional code with LLM‑driven logic so designers can choose the right balance between prompt‑driven and code‑driven flows.

**Mixed‑Mode Programming:**

- The developer still retains full control over the flow and user interface.
- The system makes multiple small calls to the LLM to handle specific checks—such as whether the user mentioned a location, or whether follow-up questions are needed.
- Each user query typically triggers dozens of lightweight LLM calls to answer questions like:
    - “Does this query refer to a location?”
    - “Is the query referencing something mentioned earlier?”
    - “Is there enough information to perform a home search?”

**Example (RealEstate):**

1. Check if `location` and `price_range` exist in memory.
2. If missing, prompt the user: “Which city are you looking in?” or “What’s your budget?”
3. Once you have both, call your search function—either coded or LLM‑augmented—to find matching properties.

> Why mix modes? It gives you reliability where you need it, and creativity where you want it.
> 

# 5. NLWeb’s REST API Endpoints

NLWeb serves two nearly identical endpoints—`/ask` for regular queries and `/mcp` for richer AI‑agent workflows. Both accept the same parameters

| Parameter | Type | Required? | Description |
| --- | --- | --- | --- |
| **query** | string | Yes | The user’s current question. |
| **site** | string | No | Identifier for which backend/site configuration to use. |
| **prev** | array | No | List of past queries for context. |
| **decontextualized_query** | string | No | Pre‑processed query with ambiguous references resolved. |
| **streaming** | boolean | No | If `true`, tokens stream back as they’re generated. |
| **query_id** | string | No | Client‑provided UUID (auto‑generated if omitted). |
| **mode** | string | No | One of `"list"`, `"summarize"`, or `"generate"`; defaults to `"list"`. |

**The returned value is a json object with the following fields:**

- `query_id`
- zero or more result attributes
- An array (soon to be moved to a richer structure, starting with [schema.org](http://schema.org/)'s ItemList) of results, each of which has:
    - `url`
    - `name`
    - `site`
    - `score`
    - `description` (generated by an llm)
    - `schema_object` (the item, from the data store, encoded in json)

# 6. Pros & Cons

## 6.1. Pros

- **Natural language-first UX:** Enables users to interact using everyday language (e.g., “Show me summer wedding outfits under $50”), reducing reliance on complex UI filters or navigation.
- **Back-end driven conversational logic:** Uses a multi-step pipeline (preprocessing, vector search, ranking, generation) to interpret and respond to user queries, allowing fine-grained control over interactions.
- **Supports structured, semantic content:** Ingests and leverages structured data formats like JSON-LD, [Schema.org](http://schema.org/), RSS, XML, and CSV—leading to more accurate and context-aware responses.
- **Pluggable LLMs and vector DBs:** Compatible with various LLMs (OpenAI, Azure, Anthropic, Gemini) and vector databases (Qdrant, Milvus, Azure Cognitive Search), all configurable via YAML.
- **Mixed-mode programming:** Combines deterministic logic (e.g., entity detection) with flexible prompt-based reasoning. Ensures reliability and adaptability in query handling.
- **Model Context Protocol (MCP) support:** Same backend serves both human users and AI agents through unified `/ask` and `/mcp` endpoints—ideal for future multi-agent workflows.
- **Highly extensible open-source architecture:** Developers can customize prompts, pipelines, models, and add new data ingestion sources easily.
- **Accessibility and multimodal readiness:** Language-first UI improves accessibility for users with disabilities and aligns well with future interfaces like voice assistants and AR/VR.

## 6.2. Cons

- **Discoverability challenges:** Purely conversational interfaces may confuse users if affordances (e.g., suggested queries, tooltips) are not visible or intuitive.
- **Risk of LLM hallucination:** Despite safeguards (ranking, prompt control), inaccurate or fabricated answers are possible. Requires provenance indicators to build trust.
- **Needs fallback UX:** Sites must gracefully handle failure cases—e.g., when NLWeb doesn't understand a query, offer traditional filters or search instead.
- **Latency and cost considerations:** Multiple LLM calls and embedding-based retrieval can increase response time and compute costs. Needs caching, batching, or edge deployment strategies.
- **No built-in privacy or monitoring tools:** Developers must handle masking of sensitive data, logging, and monitoring manually to ensure compliance and observability.
- **Complex setup and configuration:** Requires knowledge of Python, LLM APIs, vector search configuration, and YAML-based pipeline setups.

# References

- [microsoft/NLWeb: Natural Language Web](https://github.com/microsoft/NLWeb)
- [Rethinking Front-End UX: Microsoft’s NLWeb and the Rise of Natural Language Interfaces · NextSteps Blog](https://www.nextsteps.dev/posts/microsofts-nlweb)