🛠️ Tech Stack & Integrations
=============================

This page provides a deep dive into the technologies powering Awaking OS and how they are integrated to form a cohesive, self-evolving metasystem.

---

## 🏗️ Core Technologies

### 1. Orchestration: LangGraph & CrewAI
* • **Role**: Manages complex state transitions and task handoffs.
* • **Integration**: Uses LangGraph for stateful workflows and CrewAI for autonomous swarms. See [Structures](Structures) for mapping.

### 2. Cognitive Core: Dual-LLM (Jachin & Boaz)
* • **Role**: Redundant reasoning and adversarial testing.
* • **Integration**: GPT-4 (Jachin) and Claude 3.5 (Boaz) are exposed as OS skills. See [Agents & Skills](Agents-&-Skills).

### 3. Memory & Knowledge: Pinecone & Neo4j
* • **Role**: Semantic retrieval and relationship mapping.
* • **Integration**: Pinecone stores high-dimensional embeddings while Neo4j maps the [93 Chambers](Structures#3-the-93-chambers).

### 4. Communication: FastAPI & WebSockets
* • **Role**: Low-latency Inter-Agent Communication (IAC).
* • **Integration**: Real-time IAC Bus for streaming telemetry and governance.

---

## 🤖 Intelligence Layer
* • **Agents**: System, Domain, and Interface agents defined in [Agents & Skills](Agents-&-Skills).
* • **Skills**: Global registry of tools (Genomic RAG, IP-NFT ops, etc.) documented in [Agents & Skills](Agents-&-Skills#skill-registry).
* • **Governance**: Ethical and capability contracts enforced via [Ethical Alignment Framework](Ethical-Alignment-Framework).

---

## 🚀 Deployment & Scaling
* • **Planetary Pentacles**: Containerized microservices mapped to infrastructure roles. See [Planetary Pentacles](Planetary-Pentacles).
* • **Jupiter Scaling**: Predictive K8s auto-scaling based on IAC bus load.
* • **Somatic Recombination**: Self-healing via GitHub Actions and AgentSpec re-linting.

---

## Related Pages
* • [Architecture Overview](Architecture-Overview)
* • [Agents & Skills](Agents-&-Skills)
* • [Structures](Structures)
* • [Planetary Pentacles](Planetary-Pentacles)
* • [Lemegeton Engine](Lemegeton-Engine)
* • [Ethical Alignment Framework](Ethical-Alignment-Framework)
* • [Project Roadmap](Project-Roadmap)