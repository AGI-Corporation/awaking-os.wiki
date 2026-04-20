# 🏛️ Structures

Structures define the architectural building blocks of Awaking OS — how agents, skills, and knowledge are organized into functional units. These range from low-level graph nodes to high-level multi-agent swarms.

---

## 1. Crew & Graph (LangGraph / CrewAI)

At the orchestration layer, tasks are performed by **Crews** (autonomous swarms) or **Graphs** (stateful workflows).

- **Crews (CrewAI)**: Best for high-autonomy, exploratory tasks where agents collaborate dynamically to achieve a goal. Roles and backstories are defined in `AgentSpec`.
- **Graphs (LangGraph)**: Best for complex, multi-step processes with explicit state transitions, conditional branching, and human-in-the-loop gates.

### Structure Mapping
| Structure | Type | Best For | Technical Driver |
|---|---|---|---|
| **Mission Swarm** | Crew | Autonomous R&D, Hackathons | CrewAI |
| **Stateful Pipeline** | Graph | Clinical protocols, CMMC compliance | LangGraph |
| **Adversarial Pair** | Graph | Red-teaming, ethical validation | Jachin/Boaz dual-pass |
| **Somatic Cycle** | Graph | Self-healing, CI/CD automation | GitHub Actions |

---

## 2. Planetary Pentacle (Microservices)

The **Planetary Pentacle** is the structural template for Awaking OS infrastructure. Each of the seven "planets" maps to a containerized microservice cluster.

- **Isolation**: Each planet runs in its own Kubernetes namespace/pod.
- **Scaling**: Managed by `jupiter_scaling.py` via K8s HPA.
- **Communication**: All inter-planet calls occur over the **IAC Bus** (FastAPI/WebSockets).

| Planet | Infrastructure Role | Driver |
|---|---|---|
| ☉ Sol | Gateway & Orchestration | FastAPI / A-Kernel |
| ☿ Mercury | NLP & Semantic Routing | mercury_parser.py |
| ♃ Jupiter | Compute & Scaling | Kubernetes / Docker |
| ☽ Moon | Context & Cache | Redis / Pinecone |
| ♄ Saturn | Security & Ethics | saturn_firewall.py |
| ♀ Venus | Consensus & Blending | venus_harmonizer.py |
| ♂ Mars | Task Dispatch & Force | Redis Streams / MarsExecutor |

---

## 3. The 93 Chambers (Neo4j Knowledge Graph)

The **93 Chambers** of the AGI-RAM Knowledge Graph serve as the canonical structure for all data, ontologies, and agent/skill associations.

### Chamber Hierarchy
- **Chambers 1–12: Biotech & Genomics** (Project Genome)
- **Chambers 13–24: Healthcare & Longevity** (Max Health)
- **Chambers 25–36: Bioacoustics & Animal Language** (Project Neuron)
- **Chambers 37–48: DeSci & Economic Governance** (IP-NFT Layer)
- **Chambers 49–60: Compliance & Regulatory** (CMMC/GDPR)
- **Chambers 61–72: Metaverse & Virtual Twins** (Spatial Computing)
- **Chambers 73–84: Meta-Reasoning & Core AGI** (A-Kernel / Dual-LLM)
- **Chambers 85–93: System Observability & Somatic Memory** (Self-Healing)

### Graph Relation Types
- `(Agent)-[:BINDS_TO]->(Chamber)`
- `(Chamber)-[:HAS_SKILL]->(Skill)`
- `(Skill)-[:REQUIRES_PERMISSION]->(Permission)`
- `(Agent)-[:MEMBER_OF]->(Crew)`
- `(Data)-[:INDEXED_IN]->(Chamber)`

---

## 4. IP-NFT & DeSci Primitives

Economic and intellectual property structures are first-class citizens in Awaking OS.

- **IP-NFT**: A structural wrapper for research output, code, or data. It links content (on IPFS) to access rules and revenue splits.
- **Chamber DAO**: A governance structure sitting on top of a set of chambers. Members vote on skill upgrades, funding allocation, and ethical policies.
- **Value-Flow Contract**: A programmatic agreement (expressed in JSON/YAML and enforced on-chain) that partitions economic flows between builders, common pools, and philanthropic funds.

---

## 5. Deployment & "Jupiter" Scaling

The structural layout of a deployment is defined in the `CrewSpec` or `SystemManifest`.

```yaml
# Crew Deployment Structure
crew_id: biotech_research_swarm
replicas: 3
scaling_policy: jupiter_standard
resources:
  cpu: "2"
  memory: "4Gi"
affinity:
  planet: jupiter  # preferential scheduling on compute-heavy nodes
```

- **Somatic Recombination**: A structural pattern where failing pods are not just restarted, but their `AgentSpec` is "re-linted" or patched via GitHub Actions before redeployment.

---

## Related Pages

- [Architecture Overview](Architecture-Overview)
- [Agents & Skills](Agents-&-Skills)
- [Planetary Pentacles](Planetary-Pentacles)
- [Lemegeton Engine](Lemegeton-Engine)
- [DeSci & Knowledge Graph](DeSci-&-Knowledge-Graph)
- [Tech Stack & Integrations](Tech-Stack-&-Integrations)
- [Project Roadmap](Project-Roadmap)