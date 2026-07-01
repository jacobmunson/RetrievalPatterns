# Retrieval-Augmented Generation (RAG) Patterns Demo

## Presentation Abstract

> This presentation explores the evolution of Retrieval-Augmented Generation (RAG) from basic vector search to fully autonomous multi-hop workflows. Through a live, interactive visualization of 9 distinct RAG architectures, we will demonstrate how advanced techniques like query routing, semantic reranking, and dynamic web fallback systematically solve the most common LLM production failures. Attendees will leave with a practical framework for scaling generative applications to handle complex, real-world reasoning tasks.

## Overview

This project is designed as a complete, lightweight, framework-free reference implementation of 9 core RAG patterns currently used in production.

It includes:
1. **Interactive Dashboard:** A visual web app served directly by a FastAPI backend that highlights pipeline data flows (query expansion, ranking, self-critique, graph hops, and agent traces) in real-time.
2. **Fictional Scenario Dataset ("NovaSpace Logistics"):** A custom generated space logistics dataset engineered specifically to highlight failure modes and RAG optimization patterns.
3. **Ollama Integration:** Queries are routed to your local Ollama LLM and embedding models (with a robust offline mock fallback mechanism built in, ensuring the demo never crashes on stage).

---

## Quick Start Setup

### 1. Configure Local Ollama
Ensure you have [Ollama](https://ollama.com) installed and running, then pull the recommended models:
```bash
# Pull the embedding model
ollama pull nomic-embed-text

# Pull the default LLM (Mistral or Llama 3)
ollama pull mistral
```

### 2. Install Dependencies
Install the lightweight, framework-free Python dependencies:
```bash
pip install -r backend/requirements.txt
```

### 3. Launch the Server
Start the unified FastAPI server:
```bash
python backend/main.py
```

Open your browser and navigate to:
**[http://localhost:8000](http://localhost:8000)**

---

## 30-60 Minute Presentation Playbook

Use the following outline and demo scripts to guide your live presentation.

### Section 1: Introduction to RAG Complexity (10 mins)
* **Goal:** Set the stage. Explain that RAG is no longer a single "retrieve-and-generate" script, but rather an evolutionary ladder of increasing complexity.
* **Key Concept:** Each tier of complexity is built to solve a specific production failure mode (accuracy, stale data, relation reasoning, or multi-step logic).

---

### Section 2: Live Demos (30 mins)

Switch to the web dashboard and walk through these patterns sequentially:

#### Demo 1: Naive RAG (The Baseline)
* **What it is:** Basic vector similarity retrieval.
* **How to demo:**
  * Select **1. Naive RAG**.
  * Click the prompt: *"What fuel does the Nova-9 rocket use?"*
  * **Observation:** Explain the flow: Query $\rightarrow$ Embedding $\rightarrow$ Cosine Similarity $\rightarrow$ LLM.
  * **The Failure Mode:** Click the prompt: *"how do we lock cargo?"*
  * **Observation:** Notice that Naive RAG struggles or returns a generic response because the document library uses the term **"Payload Lock Device (PLD)"** instead of the user's term "lock cargo."

#### Demo 2: Hybrid Search RAG (Lexical + Semantic)
* **What it is:** Combines BM25 keyword matching with Vector search.
* **How to demo:**
  * Select **2. Hybrid Search RAG**.
  * Click the prompt: *"Tell me about error ERR_COMMS_TR20."*
  * **Observation:** See the query branch to both BM25 and Vector matching in parallel, merging results via Reciprocal Rank Fusion (RRF). 
  * **Key point:** Vector embeddings often fail on specific IDs (like `ERR_COMMS_TR20`), but keyword search captures them instantly.

#### Demo 3: Reranking RAG (Noise Reduction)
* **What it is:** Retrieves a larger subset of documents and uses a second-stage reranker to filter out irrelevant chunks.
* **How to demo:**
  * Select **3. Reranking RAG**.
  * Click the prompt: *"cargo price for scientific payloads"*
  * **Observation:** Notice that 4 chunks are initially retrieved, but the LLM relevance grader re-scores them, sorting the custom payload pricing to the top and dropping irrelevant background context.

#### Demo 4: HyDE RAG (Solving Mismatched Vocabulary)
* **What it is:** Generates a hypothetical answer first, then uses that answer to search the document database.
* **How to demo:**
  * Select **4. HyDE RAG**.
  * Click the prompt: *"how do we lock cargo?"*
  * **Observation:** Watch the pipeline generate a hypothetical answer describing locking cargo, then use that technical description to match the **Payload Lock Device (PLD)** document chunk perfectly.

#### Demo 5: Contextual RAG (Conversation History)
* **What it is:** Compresses conversation history to generate a standalone query for follow-up turns.
* **How to demo:**
  * Select **5. Contextual RAG**.
  * Click the prompt: *"What about the second one?"*
  * **Observation:** The system compresses the history (which discussed LEO and GTO rates) and rewrites the query to *"NovaSpace GTO cargo transport rates,"* retrieving the correct document.

#### Demo 6: Corrective RAG (CRAG) (Dynamic Web Verification)
* **What it is:** Checks retrieval score. If relevance is low, it falls back to an external web search.
* **How to demo:**
  * Select **6. Corrective RAG**.
  * **Internal Pass:** Click *"Explain the automated clamp sequence."* (Passes local relevance).
  * **Web Fallback:** Click *"Current launch weather status at Cape Canaveral."*
  * **Observation:** The local database has no weather data. The relevance check fails, and the pipeline triggers a live DuckDuckGo search to fetch the real-time weather at Cape Canaveral.

#### Demo 7: GraphRAG (Multi-Hop Connectivity)
* **What it is:** Traverses an entity-relationship graph to trace connections.
* **How to demo:**
  * Select **7. GraphRAG**.
  * Click the prompt: *"Which engine model powers the rocket carrying NASA-Lab cargo?"*
  * **Observation:** Explain that Naive search fails because no single document links NASA-Lab directly to Merlin-X. The graph linker follows the hops: `NASA-Lab` $\rightarrow$ `Payload-A` $\rightarrow$ `Nova-9` $\rightarrow$ `Merlin-X`, constructing a perfect answer.

#### Demo 8: Adaptive RAG (Dynamic Routing)
* **What it is:** Classifies query intent first, then routes the request to Naive, Graph, or Corrective RAG.
* **How to demo:**
  * Select **8. Adaptive RAG**.
  * Click *"Which fuel pad destination details relate to NASA cargo?"* (Routes to GraphRAG).
  * Click *"Launch weather at Cape Canaveral."* (Routes to Corrective RAG).

#### Demo 9: Agentic RAG (Autonomous Problem Solving)
* **What it is:** ReAct loop agent that selects and executes tools iteratively.
* **How to demo:**
  * Select **9. Agentic RAG**.
  * Click the prompt: *"Determine the location of Pad-40 and query weather status."*
  * **Observation:** Watch the Agent think, execute `graph_search('Pad-40')`, examine the output (`Cape-Canaveral`), plan the next step, execute `web_search('Cape Canaveral weather')`, and synthesize the final answer.

---

### Section 3: Strategic Recommendations & Q&A (10 mins)
* **Takeaway 1:** *Start simple.* 80% of production issues are solved by upgrading to Hybrid Search + Reranking.
* **Takeaway 2:** Use GraphRAG and Agentic RAG only when the query requires multi-hop relations or autonomous multi-step decision workflows.
* **Takeaway 3:** Design user interfaces that accommodate higher agent latency (e.g., streaming logs or step indicators).
