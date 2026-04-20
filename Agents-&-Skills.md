# 🤖 Agents & Skills

This page defines the agent taxonomy, skill registry, and integration contracts that form the operational intelligence layer of Awaking OS. Agents and skills are first-class OS primitives, not just code modules.

---

## Agent Taxonomy

Every agent in Awaking OS declares a type, capability set, memory bindings, and policy hooks. There are three primary categories:

### 1. System Agents

System agents manage orchestration, governance, and observability at the kernel level. They operate across the full LangGraph/CrewAI graph and are always active.

| Agent | Module | Role | Planetary Hook |
|---|---|---|---|
| A-Kernel | `a_kernel.py` | Master scheduler & lifecycle manager | ☉ Sol Illuminator |
| Policy Agent | `policy_agent.py` | Ethical linting & alignment enforcement | ♄ Saturn Firewall |
| Observability Agent | `observability_agent.py` | Telemetry, tracing, Grafana push | ☽ Moon Memory |
| Somatic Agent | `somatic_agent.py` | Self-healing, GitHub Actions trigger | ♃ Jupiter Scaling |
| Consensus Agent | `consensus_agent.py` | Byzantine fault-tolerant voting | ♀ Venus Harmonizer |

### 2. Domain Agents

Domain agents handle specialized knowledge work within a specific field. Each binds to one or more of the 93 Chambers in Neo4j and declares its input/output contracts.

| Agent | Domain | Chamber Binding | Primary Skill Set |
|---|---|---|---|
| Genome Agent | Biotech / Genomics | Chambers 1–12 | genomic_rag, variant_annotation, clinical_protocol |
| Neuro Agent | Neuroscience / Healthcare | Chambers 13–24 | eeg_parse, neural_embed, longevity_eval |
| Bioacoustics Agent | Animal Communication | Chambers 25–36 | audio_spectrogram, species_classifier, translation_pipeline |
| DeSci Agent | Decentralized Science | Chambers 37–48 | ip_nft_ops, dao_governance, funding_proposal |
| Compliance Agent | Regulatory / CMMC | Chambers 49–60 | cmmc_scan, gdpr_check, audit_report |
| Metaverse Agent | Virtual Worlds / Digital Twin | Chambers 61–72 | scene_graph, avatar_sync, spatial_index |
| Research Agent | Deep Research / RAG | Chambers 73–84 | web_search, arxiv_fetch, knowledge_synthesis |

### 3. Interface Agents

Interface agents sit at the OS boundary — they translate external signals into IAC bus messages and vice versa.

| Agent | Interface | Transport | Notes |
|---|---|---|---|
| API Gateway Agent | REST / GraphQL | FastAPI | Rate-limited via ♄ Saturn |
| WebSocket Agent | Real-time streaming | WebSockets | Telemetry & live collab |
| CLI Agent | Terminal / shell | stdin/stdout | Dev tooling & hackathon use |
| UI Co-pilot Agent | React frontend | WebSockets | Copilot overlay for all apps |
| Protocol Bridge Agent | Web3 / IPFS | HTTP + RPC | DeSci & IP-NFT interactions |

---

## AgentSpec Schema

All agents are declared via a typed `AgentSpec`. This is the canonical registration format used by the A-Kernel and Skill Registry.

```yaml
# Example: Genome Agent
agent_id: genome_agent
agent_type: domain  # system | domain | interface
version: "1.2.0"
description: "Handles genomic RAG, variant annotation, and clinical protocol drafting."

capabilities:
  - genomic_rag
  - variant_annotation
  - clinical_protocol_draft
  - furm_impact_check

memory:
  short_term: moon_memory          # Redis via MoonMemory
  long_term: pinecone_chambers     # Index: moon-93-chambers
  graph_binding: neo4j_chambers_1_12

policies:
  ethical_gate: saturn_firewall
  capability_level: agi_level_2
  impact_contract: healthcare_furm
  value_flow: desci_pool_20pct

llm_routing:
  primary: jachin   # GPT-4 for structured reasoning
  adversarial: boaz # Claude 3.5 / Llama-3 for stress testing

planetary_hooks:
  - mercury_parser   # receives parsed intents
  - sol_illuminator  # routed by master orchestrator
  - saturn_firewall  # output gated before delivery
```

---

## Skill Registry

Skills are stateless (or minimally stateful) tools that agents invoke. Every skill has a typed signature, declared side effects, and required permissions. Skills are registered globally and discoverable by any agent or LangGraph/CrewAI node.

### Core Skills

| Skill ID | Description | Side Effects | Required Permission |
|---|---|---|---|
| `retrieval.pinecone` | Semantic vector search over 93 Chambers | None (read-only) | pinecone_read |
| `graph.neo4j_query` | Cypher query over knowledge graph | None (read-only) | neo4j_read |
| `graph.neo4j_update` | Write/update nodes and edges | Writes to Neo4j | neo4j_write |
| `llm.jachin_reason` | Structured reasoning via GPT-4 (Jachin) | Token spend | llm_core |
| `llm.boaz_adversarial` | Adversarial/creative pass via Boaz LLM | Token spend | llm_core |
| `eval.capability_check` | Run AGI-levels capability benchmark | Compute | eval_runner |
| `eval.furm_impact` | Run FURM healthcare impact check | Compute | eval_runner |
| `ip_nft.register` | Register work as IP-NFT on-chain | On-chain tx | ip_nft_write |
| `ip_nft.query` | Query IP-NFT metadata and access rules | None | ip_nft_read |

### OS Skills

| Skill ID | Description | Side Effects | Required Permission |
|---|---|---|---|
| `deploy.docker_build` | Build and push Docker image | Docker registry write | deploy_ops |
| `deploy.k8s_scale` | Adjust Kubernetes pod replicas | K8s cluster write | k8s_ops |
| `heal.somatic_trigger` | Trigger Somatic Recombination self-heal | GitHub Actions dispatch | github_actions |
| `log.iac_bus_emit` | Emit structured event to IAC bus | IAC bus write | iac_write |
| `telemetry.grafana_push` | Push metrics to Grafana Cloud | Grafana write | grafana_ops |

### Domain Skills

| Skill ID | Description | Domain |
|---|---|---|
| `bio.genomic_rag` | RAG pipeline over genomic literature | Biotech |
| `bio.variant_annotation` | Annotate genetic variants against known databases | Biotech |
| `bio.clinical_protocol` | Draft clinical study protocols from structured data | Healthcare |
| `audio.spectrogram` | Generate mel-spectrogram from audio input | Bioacoustics |
| `audio.species_classify` | Classify animal species from audio embedding | Bioacoustics |
| `audio.translation_pipeline` | Run full animal-to-text translation pipeline | Bioacoustics |
| `desci.ip_nft_ops` | Full IP-NFT lifecycle (register, license, transfer) | DeSci |
| `desci.dao_governance` | Submit and vote on DAO proposals | DeSci |
| `desci.funding_proposal` | Draft DeSci funding proposals from research data | DeSci |
| `compliance.cmmc_scan` | Scan system for CMMC compliance gaps | Compliance |
| `compliance.gdpr_check` | Audit data flows for GDPR compliance | Compliance |
| `research.web_search` | Search the web and synthesize results | Research |
| `research.arxiv_fetch` | Fetch and parse arXiv papers | Research |
| `research.knowledge_synthesis` | Synthesize multi-source knowledge into structured output | Research |

---

## SkillSpec Schema

```yaml
# Example: genomic_rag skill
skill_id: bio.genomic_rag
version: "1.0.0"
description: "RAG pipeline over genomic and biomedical literature using Pinecone + Neo4j."

inputs:
  query: str            # Natural language genomic query
  chamber_ids: list[int] # Which of the 93 chambers to search (default: 1-12)
  top_k: int            # Number of results (default: 10)

outputs:
  results: list[dict]   # Ranked passages with metadata
  graph_context: dict   # Relevant Neo4j subgraph
  confidence: float     # Retrieval confidence score

side_effects:
  - pinecone_read
  - neo4j_read

required_permissions:
  - pinecone_read
  - neo4j_read

policies:
  impact_contract: healthcare_furm  # Requires FURM check before clinical use
  capability_level: agi_level_2
```

---

## Integration Contracts

Every agent and skill must satisfy three integration contracts to be Awaking-native:

### 1. Capability Contract
- Declare `capabilities[]` and `capability_level` (AGI-levels taxonomy: L1 Narrow → L5 General)
- Must pass `eval.capability_check` skill before promotion to production
- Capability metadata stored in Neo4j for graph-level discovery

### 2. Impact Contract
- Any agent touching clinical, genomic, or bioacoustic data must declare `impact_contract: healthcare_furm`
- The `eval.furm_impact` skill runs automatically in CI before deployment
- FURM dimensions: Fairness (demographic parity), Utility (benchmark accuracy), Reliability (drift monitoring)

### 3. Value-Flow Contract
- Declare revenue/token partitioning in `policies.value_flow`
- Default split: 60% builders, 20% DeSci commons pool, 20% philanthropic/longevity fund
- IP-NFT service enforces this on-chain via `ip_nft.register` skill

---

## Agent Lifecycle

```
Development
  └── awaking init --type=domain --name=my_agent
        (scaffolds AgentSpec + SkillSpec stubs)
          ↓
CI Validation
  └── eval.capability_check + eval.furm_impact (if healthcare domain)
        (fails PR if contracts not satisfied)
          ↓
Registration
  └── A-Kernel registers AgentSpec in Neo4j
  └── Skill Registry indexes all declared skills
          ↓
Runtime
  └── Sol Illuminator routes intents → agent
  └── Agent calls skills via IAC bus
  └── Saturn Firewall gates all outputs
          ↓
Self-Healing
  └── Observability Agent detects failure
  └── Somatic Agent triggers heal.somatic_trigger
  └── Jupiter Scaling adjusts pod count
```

---

## Jachin & Boaz: Dual-LLM Skill Routing

The cognitive core is exposed as two named skill providers rather than raw API calls:

| Provider | LLM | Invocation Pattern | Best For |
|---|---|---|---|
| **Jachin** (Stability) | GPT-4 | `llm.jachin_reason` | Structured logic, protocol drafts, compliance |
| **Boaz** (Strength) | Claude 3.5 / Llama-3 | `llm.boaz_adversarial` | Creative synthesis, red-teaming, edge cases |

Agents declare their preferred provider in `AgentSpec.llm_routing`. The A-Kernel can override routing based on load, cost, or ethical gate results from Saturn.

---

## Dev Workflow Integration

- **Scaffold**: `awaking init` generates `AgentSpec`, `SkillSpec` stubs, and test templates
- **CI Gate**: PRs must pass capability and FURM impact checks via GitHub Actions
- **Skill Discovery**: `awaking skills list --domain=biotech` queries Skill Registry from Neo4j
- **Graph Inspection**: `awaking graph --agent=genome_agent` renders chamber bindings and skill edges
- **Live Telemetry**: All agent/skill invocations emit to IAC bus → Grafana Cloud dashboard

---

## Related Pages

- [Architecture Overview](Architecture-Overview)
- [Structures](Structures)
- [Planetary Pentacles](Planetary-Pentacles)
- [Lemegeton Engine](Lemegeton-Engine)
- [Tech Stack & Integrations](Tech-Stack-&-Integrations)
- [DeSci & Knowledge Graph](DeSci-&-Knowledge-Graph)
- [Ethical Alignment Framework](Ethical-Alignment-Framework)
- [Project Roadmap](Project-Roadmap)