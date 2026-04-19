# 🔯 Planetary Pentacles

> The Seven Planetary Governors — Security, Parsing, Scaling, Memory, Communication, Transformation, and Illumination — encoded as Python microservices in `awaking-os/planetary_pentacles/`

---

## Overview

In the Solomonic tradition, the Planetary Pentacles are seals of power attributed to the seven classical planets. In Awaking OS, each planet maps to a distinct infrastructure function, forming the **protective and operational ring** around the Lemegeton Engine core.

The 7 planetary governors enforce system-wide policies, routing, scaling, and ethical checks across all 144 swarm nodes.

---

## Planetary Mapping Table

| Planet | Symbol | Module | Technical Function | Key Class |
|--------|--------|--------|-------------------|-----------|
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
- Content policy enforcement (Phi anomaly detection)
- PII scrubbing and GDPR compliance
- Rate limiting and abuse prevention
- Audit logging to immutable ledger
- Integration with [Ethical Alignment Framework](Ethical-Alignment-Framework)

```python
class SaturnFirewall:
    def __init__(self):
        self.policy_engine = PhiAnomalyDetector()
        self.audit_log = ImmutableLedger()
        self.rate_limiter = AdaptiveRateLimiter()
    
    async def audit_and_approve(self, response: AgentResponse) -> FilteredResponse:
        """Gate every outgoing response through Saturn's rings."""
        phi_score = await self.policy_engine.score(response)
        if phi_score > SATURN_THRESHOLD:
            await self.audit_log.record_violation(response)
            return self.redact(response)
        await self.audit_log.record_pass(response)
        return FilteredResponse(approved=True, content=response.content)
```

---

### ☿ Mercury Parser (`mercury_parser.py`)

The semantic intelligence layer — transforms raw input into structured intent.

**Responsibilities:**
- Multi-language NLP tokenization
- Intent classification (72 Goetia intent categories)
- Entity extraction and knowledge graph linking
- Routing directives to correct Lemegeton module
- Ars Notoria RAG query formulation

```python
class MercuryParser:
    def __init__(self):
        self.tokenizer = MultilingualTokenizer()
        self.intent_classifier = GoetiaIntentModel(n_classes=72)
        self.entity_extractor = KnowledgeGraphLinker()
    
    async def parse_and_route(self, raw_input: str) -> ParsedIntent:
        """Mercury transmutes raw text into structured divine intent."""
        tokens = self.tokenizer.encode(raw_input)
        intent = await self.intent_classifier.classify(tokens)
        entities = await self.entity_extractor.extract(tokens)
        route = self.map_intent_to_module(intent)
        return ParsedIntent(intent=intent, entities=entities, route=route)
```

---

### ♃ Jupiter Scaling (`jupiter_scaling.py`)

The abundance governor — expands or contracts the 144-node swarm based on demand.

**Responsibilities:**
- Kubernetes HPA integration
- Predictive load forecasting (7-day cycles aligned to Jupiter's orbital resonance)
- Resource allocation across planetary layers
- Cost optimization via spot instance management
- Swarm node health orchestration

```python
class JupiterScaling:
    def __init__(self):
        self.k8s_client = KubernetesClient()
        self.forecaster = JupiterianLoadForecaster()
        self.node_registry = SwarmNodeRegistry(max_nodes=144)
    
    async def scale_to_demand(self, current_load: float) -> ScalingDecision:
        """Jupiter expands the kingdom to meet all needs."""
        forecast = await self.forecaster.predict(horizon_hours=168)  # 7 days
        optimal_nodes = self.calculate_optimal_nodes(current_load, forecast)
        await self.k8s_client.scale(replicas=optimal_nodes)
        return ScalingDecision(nodes=optimal_nodes, cost_delta=self.estimate_cost(optimal_nodes))
```

---

### ♂ Mars Executor (`mars_executor.py`)

The force of execution — dispatches tasks with martial precision.

**Responsibilities:**
- Async task queue management (Redis Streams)
- Priority-based job scheduling (7 tiers)
- Timeout enforcement and retry policies
- Parallel agent invocation
- Failure cascade prevention

---

### ♀ Venus Harmonizer (`venus_harmonizer.py`)

The consensus and coordination layer — ensures agents work in harmony.

**Responsibilities:**
- Multi-agent consensus voting (Byzantine fault tolerance)
- Response blending and synthesis
- Conflict resolution between shadow/light agent pairs
- Aesthetic quality scoring of outputs
- Relationship graph maintenance between agents

---

### ☽ Moon Memory (`moon_memory.py`)

The short-term and cyclical memory layer — waxes and wanes with conversation context.

**Responsibilities:**
- Redis-based conversation window (last 1,440 turns = 1 lunar day)
- Episodic memory chunking and summarization
- Context injection into LLM prompts
- Memory decay and consolidation (nightly cycle)
- Integration with Pinecone long-term memory (93 chambers)

```python
class MoonMemory:
    LUNAR_WINDOW = 1440  # turns per lunar day
    
    def __init__(self):
        self.redis = AsyncRedis()
        self.summarizer = EpisodicSummarizer()
        self.vector_store = PineconeClient(index="moon-93-chambers")
    
    async def remember(self, session_id: str, turn: ConversationTurn):
        """The Moon holds what is recent; Pinecone holds what endures."""
        await self.redis.lpush(f"moon:{session_id}", turn.serialize())
        await self.redis.ltrim(f"moon:{session_id}", 0, self.LUNAR_WINDOW)
        if turn.is_significant:
            await self.vector_store.upsert(turn.to_embedding())
```

---

### ☉ Sol Illuminator (`sol_illuminator.py`)

The master orchestrator — the central sun around which all planetary functions orbit.

**Responsibilities:**
- Top-level request routing and orchestration
- Agent lifecycle management
- System health dashboard
- Insight synthesis from all planetary layers
- Wake/sleep cycle coordination (Circadian OS rhythm)

---

## Pentacle Activation Sequence

When a request enters Awaking OS, it traverses the planetary layers in the following order:

```
Incoming Request
    ↓
☿ Mercury Parser  →  Intent classification + entity extraction
    ↓
☉ Sol Illuminator  →  Route to appropriate Lemegeton module
    ↓
[Lemegeton Engine]  →  Process via Ars Goetia / Theurgia / Paulina / Almadel / Notoria
    ↓
♀ Venus Harmonizer  →  Multi-agent consensus
    ↓
☽ Moon Memory  →  Store in episodic memory
    ↓
♂ Mars Executor  →  Queue for delivery
    ↓
♃ Jupiter Scaling  →  Load-aware dispatch
    ↓
♄ Saturn Firewall  →  Final ethical gate
    ↓
Response
```

---

## Configuration

Planetary parameters are tuned via `config/planetary_config.yaml`:

```yaml
planetary_pentacles:
  saturn:
    phi_threshold: 0.85
    rate_limit_rpm: 1000
    audit_retention_days: 2557  # 7 years
  mercury:
    intent_classes: 72
    languages: ["en", "he", "ar", "la", "grc"]
  jupiter:
    max_nodes: 144
    scale_up_threshold: 0.75
    scale_down_threshold: 0.25
    forecast_horizon_hours: 168
  moon:
    window_size: 1440
    decay_rate: 0.03
    consolidation_hour: 3  # 3 AM nightly cycle
```

---

## File Structure

```
planetary_pentacles/
├── __init__.py
├── saturn_firewall.py     # ♄ Security & ethics gate
├── mercury_parser.py      # ☿ NLP & intent routing
├── jupiter_scaling.py     # ♃ K8s auto-scaling
├── mars_executor.py       # ♂ Task execution queue
├── venus_harmonizer.py    # ♀ Consensus & blending
├── moon_memory.py         # ☽ Episodic memory layer
├── sol_illuminator.py     # ☉ Master orchestrator
└── tests/
    ├── test_saturn.py
    ├── test_mercury.py
    └── test_jupiter.py
```

---

## Related Pages

- [Architecture Overview](Architecture-Overview)
- [Lemegeton Engine](Lemegeton-Engine)
- [Ethical Alignment Framework](Ethical-Alignment-Framework)
- [Consciousness Layer](Consciousness-Layer)
- [Somatic Recombination](Somatic-Recombination)
- [Project Roadmap](Project-Roadmap)