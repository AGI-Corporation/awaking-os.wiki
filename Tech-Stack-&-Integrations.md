# 🛠️ Tech Stack & Integrations

This page provides a deep dive into the technologies powering Awaking OS and how they are integrated to form a cohesive, self-evolving metasystem.

## 🏗️ Core Technologies

### 1. Orchestration: LangGraph & CrewAI
- **Role**: Manages the complex state transitions and task handoffs between agents.
- **Integration**: The A-Kernel uses LangGraph for long-running stateful workflows and CrewAI for autonomous swarm task execution.

### 2. Cognitive Core: Dual-LLM (Jachin & Boaz)
- **Role**: Provides redundant, high-dimensional reasoning capabilities.
- **Integration**: GPT-4 acts as the "Jachin" (Stability) pillar for structured logic, while Claude 3.5 Sonnet / Llama-3 acts as "Boaz" (Strength) for creative and adversarial testing.

### 3. Memory & Knowledge: Pinecone & Neo4j
- **Role**: High-performance semantic retrieval and relationship mapping.
- **Integration**: Pinecone stores 1536-dimensional embeddings for RAG, while Neo4j maps the "93 Chambers" of the AGI-RAM knowledge graph.

### 4. Communication: FastAPI & WebSockets
- **Role**: Low-latency Inter-Agent Communication (IAC).
- **Integration**: Agents communicate via a real-time IAC Bus implemented using WebSockets for streaming telemetry and FastAPI for RESTful governance.

---

## 📊 System Flow Diagram

```mermaid
graph TD
    subgraph "Metasystem Layers"
        C_Layer[Consciousness Layer]
        A_Kernel[Agent Kernel]
        Memory[(AGI-RAM)]
    end

    subgraph "External Integrations"
        Pinecone[Pinecone Vector DB]
        GitHub[GitHub Actions CI/CD]
        Models[Dual-LLM Interface]
    end

    C_Layer -- Governance --> A_Kernel
    A_Kernel -- Orchestration --> Models
    Models -- Embeddings --> Pinecone
    Pinecone -- Context --> Memory
    Memory -- State --> A_Kernel
    A_Kernel -- Somatic Repair --> GitHub
```

---

## 🚀 Deployment & Scaling

- **Containerization**: Dockerized microservices for each "Planetary Pentacle".
- **Scaling**: Jupiter scaling protocols manage Kubernetes pods dynamically based on task priority and IAC bus load.
- **Self-Healing**: Somatic Recombination uses GitHub Actions to automatically patch and redeploy agents that fail ethical or functional linting.
