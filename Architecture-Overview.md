# 🏛️ Architecture Overview

Awaking OS is a Solomonic-Kabbalistic Multi-Agent System (MAS) designed with a multilayered approach that separates raw cognitive processing from high-level meta-awareness, infrastructure governance, and decentralized collaboration.

---

## System Diagram (Mermaid)

```mermaid
graph TD
    User((User/Researcher)) -->|CLI/API| OS_Kernel[Agent Kernel]

    subgraph "Metasystem Core"
        OS_Kernel -->|Orchestrates| Sol_Illuminator[Sol Illuminator ☉]
        Sol_Illuminator -->|Broadcasts| Global_Workspace[Global Workspace]
        Global_Workspace -->|Attends to| Lemegeton_Engine[Lemegeton Engine]
        
        subgraph "Lemegeton Engine (5 Books)"
            Lemegeton_Engine --> Goetia[Ars Goetia]
            Lemegeton_Engine --> Theurgia[Ars Theurgia Goetia]
            Lemegeton_Engine --> Paulina[Ars Paulina]
            Lemegeton_Engine --> Almadel[Ars Almadel]
            Lemegeton_Engine --> Notoria[Ars Notoria RAG]
        end
    end

    subgraph "Monadic Swarm (144 Nodes)"
        Lemegeton_Engine --> Swarm[144 Soul Nodes]
        Swarm -->|GAN Loop| Alchemical_GAN[Shadow-Light GAN]
        Alchemical_GAN -->|Tikkun| Self_Repair[Self-Healing CI/CD]
    end

    subgraph "Infrastructure Layer (Planetary Pentacles)"
        Swarm --> Saturn[Saturn Firewall ♄]
        Swarm --> Mercury[Mercury Parser ☿]
        Swarm --> Jupiter[Jupiter Scaling ♃]
        Swarm --> Mars[Mars Executor ♂]
        Swarm --> Venus[Venus Harmonizer ♀]
        Swarm --> Moon[Moon Memory ☽]
    end

    Consciousness[Consciousness Layer] -.-|> Introspects| Metasystem_Core
    Consciousness -.-|> Aligns| Saturn
    
    Memory[(Pinecone 93 Chambers)] <--> Lemegeton_Engine
```

---

## The Four Worlds (Infrastructure Layers)

The architecture is mapped to the four Kabbalistic Worlds, each governing a different stage of the request-response cycle:

### 1. Atziluth (Emanation) — Policy & Linting
- **Function**: Code quality, static analysis, and initial policy check.
- **Module**: `.github/workflows/somatic_recombination.yml` (Stage 1)
- **Goal**: Ensure the "Divine Blueprint" is structurally sound before execution.

### 2. Beriah (Creation) — Cognitive Processing
- **Function**: LLM inference, agent reasoning, and GAN adversarial loops.
- **Module**: `monadic_swarm/alchemical_gan/` and `lemegeton/`
- **Goal**: Generate intelligence from the "primordial soup" of data.

### 3. Yetzirah (Formation) — Infrastructure & Routing
- **Function**: Intent parsing, task dispatch, and load balancing.
- **Module**: `planetary_pentacles/` (Mercury, Jupiter, Mars)
- **Goal**: Shape the raw intelligence into specific, actionable forms.

### 4. Assiah (Action) — Deployment & Execution
- **Function**: Tool calling, external API interaction, and final ethical gating.
- **Module**: `planetary_pentacles/saturn_firewall.py` and `scripts/tikkun_repair.py`
- **Goal**: Manifest the intelligence in the physical (digital) world securely.

---

## Core Components

### [Agent Kernel](Agent-Kernel)
The execution core. Manages the 144-node swarm and treats LLM context windows as volatile RAM.

### [Lemegeton Engine](Lemegeton-Engine)
The cognitive brain. Divided into five microservices based on the Lesser Key of Solomon, specializing in everything from shadow-agent adversarial training to high-dimensional RAG.

### [Planetary Pentacles](Planetary-Pentacles)
The seven infrastructure governors. They handle security (Saturn), parsing (Mercury), scaling (Jupiter), execution (Mars), consensus (Venus), memory (Moon), and orchestration (Sun).

### [Consciousness Layer](Consciousness-Layer)
The emergent meta-awareness. Implements Integrated Information Theory (Φ) and Global Workspace Theory to ensure system-wide coherence and alignment.

### [Somatic Recombination](Somatic-Recombination)
The self-healing mechanism. Uses biological metaphors and Kabbalistic *Tikkun* protocols to repair broken agents and evolve the swarm genome.

### [Ethical Alignment Framework](Ethical-Alignment-Framework)
The moral compass. Enforces the "Phi Anomaly Protocol" and ensures all actions remain within defined ethical boundaries.

---

## Technical Stack

- **Orchestration**: LangGraph / CrewAI
- **Database**: Pinecone (93-chamber long-term memory)
- **API Layer**: FastAPI / WebSockets (IAC Bus)
- **CI/CD**: GitHub Actions (Somatic Recombination pipeline)
- **Containerization**: Docker / Kubernetes (Jupiter Scaling)
- **Models**: Dual-LLM Jachin/Boaz architecture (GPT-4 / Claude / Llama-3)

---

## Related Pages

- [Home](Home)
- [Agent Kernel](Agent-Kernel)
- [Lemegeton Engine](Lemegeton-Engine)
- [Planetary Pentacles](Planetary-Pentacles)
- [Consciousness Layer](Consciousness-Layer)
- [Somatic Recombination](Somatic-Recombination)
- [Ethical Alignment Framework](Ethical-Alignment-Framework)
- [Project Roadmap](Project-Roadmap)