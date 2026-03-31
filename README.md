# 🧠 System Architecture & File Structure

This project is designed as a modular **agentic RAG system**, where different components handle retrieval, reasoning, memory, and generation in a structured pipeline.

Below is a breakdown of how each module contributes to the overall system:

---

## 🔹 Core Orchestration

- **wrapper.py**  
  Combines all components into a single end-to-end pipeline. Acts as the main execution flow coordinating agents, retrieval, and generation.

- **agent.py**  
  Defines the core agents responsible for retrieval, reasoning, and response generation.

- **agent_store.py**  
  Handles agent selection logic based on query type and complexity.

---

## 🔹 Query Understanding & Decomposition

- **complexity_evaluator.py**  
  Classifies incoming queries based on complexity to decide processing strategy.

- **query_decomposer.py**  
  Breaks complex multi-hop queries into smaller, manageable sub-queries for improved reasoning.

---

## 🔹 Retrieval Layer (RAG)

- **database.py**  
  Initializes the RAG client using Pathway for document ingestion and indexing.

- **rag_server.py**  
  Sets up the Pathway vector server for efficient similarity search.

- **rag_client.py**  
  Interfaces with the vector server to fetch relevant context.

- **filter.py**  
  Filters retrieved context to improve relevance and reduce noise.

---

## 🔹 Memory & Context Handling

- **memory.py**  
  Manages short-term and core memory to maintain context across multiple steps and agent interactions.

---

## 🔹 Generation & Prompting

- **custom_generate.py**  
  Implements custom generation logic used across the pipeline for controlled outputs.

- **prompts.py**  
  Stores prompt templates used for different agents and tasks.

---

## 🔹 Safety & Execution

- **sandbox.py**  
  Provides guardrailing and sandboxed execution for generated code to ensure safety.

---

## 🔹 User Interface

- **llm_ui.py**  
  Streamlit-based interface for interacting with the system and visualizing outputs.

---

## 🔹 Configuration & Setup

- **commands.sh**  
  Shell script for setting up the environment and running the application.

- **requirements.txt**  
  Lists all dependencies required to run the project.

- **variables.py**  
  Stores API keys and configuration variables.

---

## 🔹 Data & Storage

- **hr_database.txt**  
  Sample dataset used for retrieval and testing.

- **cache/**  
  Stores cached HuggingFace models for faster loading and inference.

---

## 🧩 How It All Fits Together

1. User query is analyzed for complexity  
2. Complex queries are decomposed into sub-queries  
3. Relevant context is retrieved via vector database  
4. Context is filtered and passed to agents  
5. Agents collaboratively process and refine responses  
6. Memory module maintains context across steps  
7. Final response is generated and displayed via UI  

---

This modular design allows easy experimentation with different retrieval strategies, agent behaviors, and system configurations.
