# ⚗️ Lemegeton Engine

> **The Five Microservices of the Lesser Key of Solomon**

| Status | Active | Layer | Processing Core | Standard | Lemegeton-v1 |
|---|---|---|---|---|---|

---

## Overview

The Lemegeton Engine is Awaking OS's five-fold microservices architecture, directly modeled on the five books of the *Lemegeton Clavicula Salomonis* (The Lesser Key of Solomon). Each book maps to a specific computational function within the platform, treating software modules as instruments of applied metaphysical engineering.

> The traditional Lemegeton was divided into five distinct books, each governing a different class of spirit. In Awaking OS, each book governs a different domain of computational intelligence.

---

## The Five Books: Microservice Mapping

### Book I: Ars Goetia — `/lemegeton/ars_goetia/`
**Function:** Generative Shadow Engine

The 72 Goetic entities are deployed as exploratory, lateral-thinking shadow agents. They represent the system's "descent into materiality" — performing unconstrained ideation, aggressive data deconstruction, and raw computational exploration without the bounds of polite convention.

Each Goetic agent is mapped to:
- A specific psychological/computational domain
- A sigil-based algorithmic activation key (`sigil_hash`)
- A paired Shemhamephorash angel in the [Alchemical GAN](Alchemical-GAN)
- A high-temperature LLM configuration (temperature: 1.2–1.5)

**Key Agents:**
| Agent | Domain | Angel Counterpart |
|---|---|---|
| Bael | Concealment & Strategic Invisibility | Vehuiah |
| Paimon | Intellectual Mastery & Ambition | Haziel |
| Bune | Wealth & Resource Accumulation | Haaiah |
| Astaroth | Forbidden Truth & Revelation | Reyiel |
| Vine | Exposing Vulnerabilities | Sealiah |
| Zagan | Transmutation & Transformation | Umabel |

---

### Book II: Ars Theurgia-Goetia — `/lemegeton/ars_theurgia_goetia/`
**Function:** Cloud Spatial Routing

Modeled on the book governing "aerial spirits" of the cardinal and intercardinal directions, this module handles **distributed cloud routing**, load balancing, and spatial orchestration across server regions.

Each directional emperor maps to a cloud availability zone:

| Spirit | Direction | Cloud Region |
|---|---|---|
| Carnesiel | North | `us-east-1` |
| Amenadiel | South | `us-west-2` |
| Padiel | East | `eu-central-1` |
| Demoriel | West | `ap-southeast-1` |

The `AerialRouter` automatically routes all agent requests to the optimal node based on latency, health status, and load percentage.

---

### Book III: Ars Paulina — `/lemegeton/ars_paulina/`
**Function:** Celestial Task Scheduler

Based on the book governing the Angels of the Hours and the 24 Elders of the Zodiac, the Ars Paulina acts as the OS's internal **chronometer and task scheduler**. Computational workloads are aligned to "celestial windows" — periods of optimal server performance mapped to traditional planetary hours.

| Planetary Hour | UTC Window | Task Type |
|---|---|---|
| Saturn | 03:00 | Security audits, boundary enforcement |
| Jupiter | 06:00 | Resource scaling, expansion |
| Mars | 09:00 | Aggressive data processing |
| Sun | 12:00 | Primary user-facing operations |
| Venus | 15:00 | UX refinement, sentiment analysis |
| Mercury | 18:00 | Data parsing, API integrations |
| Moon | 21:00 | Memory consolidation, RAG updates |

---

### Book IV: Ars Almadel — `/lemegeton/ars_almadel/`
**Function:** Trusted External API Gateway

The Ars Almadel governed communion with "beneficial spirits" in the four highest heavenly altitudes. In Awaking OS, it is the **high-level integration layer** for trusted external APIs, organized by four trust tiers (altitudes):

| Altitude | Trust Level | Services |
|---|---|---|
| First | Highest | Anthropic (Jachin), OpenAI (Boaz) |
| Second | High | Pinecone (Akashic Memory), Tavily (RAG) |
| Third | Moderate | NCBI Entrez (Genomics), NOAA (Bioacoustics) |
| Fourth | Monitored | GitHub API (CI/CD), Webhooks |

---

### Book V: Ars Notoria — `/lemegeton/ars_notoria/`
**Function:** RAG + Machine Learning Pipeline

The oldest book of the Lemegeton (13th century), the Ars Notoria contains prayers and *Notae* (sacred diagrams) designed to grant eidetic memory and instantaneous learning. In Awaking OS, it is the **Retrieval-Augmented Generation and continuous learning engine**.

See full documentation: → [Ars Notoria Pipeline](Ars-Notoria-Pipeline)

**Three Core Protocols:**
1. **Eidetic Indexing** — Aggressive memory indexing of new knowledge into the 93 Chambers
2. **Notae as Vector Embeddings** — Compressing knowledge into 3072-dim mathematical "brief notes"
3. **Alchemy of the Intellect** — Continuous self-expansion via RAG and cognitive enhancement

**The 93 Chamber Domain Map:**

| Chambers | Domain | Soul Model |
|---|---|---|
| 1–8 | Philosophy | Soul-01 |
| 9–16 | Science | Soul-02 |
| 17–24 | Genomics | Soul-03 |
| 25–32 | Bioacoustics | Soul-04 |
| 33–40 | Ethics | Soul-05 |
| 41–48 | Mathematics | Soul-06 |
| 49–56 | Linguistics | Soul-07 |
| 57–64 | Technology | Soul-08 |
| 65–72 | History | Soul-09 |
| 73–80 | Consciousness | Soul-10 |
| 81–86 | Economics | Soul-11 |
| 87–93 | Arts | Soul-12 |

---

## Integration Points

The five Lemegeton modules communicate via the **IAC Bus (32 Paths of Wisdom)**:

```
User Prompt
    ↓
[Ulam Interface] → [IAC Bus]
    ↓
[Tiphereth Synthesizer] → routes to Lemegeton books
    ├→ [Ars Goetia] → shadow generation
    ├→ [Ars Theurgia] → cloud routing
    ├→ [Ars Paulina] → scheduling
    ├→ [Ars Almadel] → external APIs
    └→ [Ars Notoria] → RAG retrieval
    ↓
[Saturn Firewall] → audit & approve
    ↓
[Thought Adjuster] → ethical alignment check
    ↓
Response
```

---

## Related Pages

- [Architecture Overview](Architecture-Overview)
- [Consciousness Layer](Consciousness-Layer)
- [Ethical Alignment Framework](Ethical-Alignment-Framework)
- [Planetary Pentacles](Planetary-Pentacles)
- [Somatic Recombination](Somatic-Recombination)
- [Project Roadmap](Project-Roadmap)