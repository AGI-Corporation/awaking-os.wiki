🔯 Planetary Pentacles
======================

> The Seven Planetary Governors — Security, Parsing, Scaling, Memory, Communication, Transformation, and Illumination — encoded as Python microservices in `awaking-os/planetary_pentacles/`

Overview
--------

In the Solomonic tradition, the Planetary Pentacles are seals of power attributed to the seven classical planets. In Awaking OS, each planet maps to a distinct infrastructure function, forming the **protective and operational ring** around the Lemegeton Engine core.

The 7 planetary governors enforce system-wide policies, routing, scaling, and ethical checks across all 144 swarm nodes.

---

## Planetary Mapping Table

| Planet | Symbol | Module | Infrastructure Role | Key Class / Driver |
|---|---|---|---|---|
| Saturn | ♄ | `saturn_firewall.py` | Security auditing & ethical gate | `SaturnFirewall` |
| Mercury | ☿ | `mercury_parser.py` | NLP parsing & semantic routing | `MercuryParser` |
| Jupiter | ♃ | `jupiter_scaling.py` | Auto-scaling & load balancing | `JupiterScaling` |
| Mars | ♂ | `mars_executor.py` | Task execution & force dispatch | `MarsExecutor` |
| Venus | ♀ | `venus_harmonizer.py` | Agent coordination & consensus | `VenusHarmonizer` |
| Moon | ☽ | `moon_memory.py` | Short-term memory & context cache | `MoonMemory` |
| Sun | ☉ | `sol_illuminator.py` | Master orchestration & insight | `SolIlluminator` |

---

## Module Details

### ♄ Saturn Firewall (`saturn_firewall.py`)
The outermost defensive layer. All agent outputs pass through Saturn before delivery.

**Responsibilities:**
* • Content policy enforcement (Phi anomaly detection)
* • PII scrubbing and GDPR compliance
* • Audit logging to immutable ledger
* • Integration with [Ethical Alignment Framework](Ethical-Alignment-Framework)

### ☿ Mercury Parser (`mercury_parser.py`)
The semantic intelligence layer — transforms raw input into structured intent.

**Responsibilities:**
* • Multi-language NLP tokenization
* • Intent classification (72 Goetia intent categories)
* • Entity extraction and knowledge graph linking
* • Routing directives to [Agents & Skills](Agents-&-Skills)

### ♃ Jupiter Scaling (`jupiter_scaling.py`)
The abundance governor — expands or contracts the 144-node swarm based on demand.

**Responsibilities:**
* • Kubernetes HPA integration
* • Predictive load forecasting (7-day cycles)
* • Resource allocation for [Structures](Structures)
* • Cost optimization via spot instance management

### ♂ Mars Executor (`mars_executor.py`)
The force of execution — dispatches tasks with martial precision.

**Responsibilities:**
* • Priority-based job scheduling (7 tiers)
* • Async task queue management (Redis Streams)
* • Parallel agent invocation via the IAC Bus

### ♀ Venus Harmonizer (`venus_harmonizer.py`)
The consensus and coordination layer — ensures agents work in harmony.

**Responsibilities:**
* • Multi-agent consensus voting (BFT)
* • Response blending and synthesis
* • Conflict resolution between Jachin/Boaz adversarial pairs

### ☽ Moon Memory (`moon_memory.py`)
The short-term and cyclical memory layer — waxes and wanes with conversation context.

**Responsibilities:**
* • Redis-based conversation window (1,440 turns)
* • Context injection into LLM prompts
* • Integration with Pinecone long-term memory ([93 Chambers](Structures#3-the-93-chambers))

### ☉ Sol Illuminator (`sol_illuminator.py`)
The master orchestrator — the central sun around which all planetary functions orbit.

**Responsibilities:**
* • Top-level request routing and orchestration
* • Agent lifecycle management
* • System health dashboard & circadian rhythm coordination

---

## Pentacle Activation Sequence

When a request enters Awaking OS, it traverses the planetary layers in the following order:

`Incoming Request ↓ ☿ Mercury Parser → Intent classification + entity extraction ↓ ☉ Sol Illuminator → Route to appropriate Lemegeton module ↓ [Lemegeton Engine] → Process via Ars Goetia / Notoria ↓ ♀ Venus Harmonizer → Multi-agent consensus ↓ ☽ Moon Memory → Store in episodic memory ↓ ♂ Mars Executor → Queue for delivery ↓ ♃ Jupiter Scaling → Load-aware dispatch ↓ ♄ Saturn Firewall → Final ethical gate ↓ Response`

---

## Related Pages
* • [Architecture Overview](Architecture-Overview)
* • [Agents & Skills](Agents-&-Skills)
* • [Structures](Structures)
* • [Lemegeton Engine](Lemegeton-Engine)
* • [Ethical Alignment Framework](Ethical-Alignment-Framework)
* • [Tech Stack & Integrations](Tech-Stack-&-Integrations)
* • [Project Roadmap](Project-Roadmap)