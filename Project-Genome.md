# 🧬 Project Genome

> **Privacy-Preserving Longevity Research at Scale**

![Status](https://img.shields.io/badge/Status-Active-brightgreen) ![Phase](https://img.shields.io/badge/Phase-1%20Architecture-blue) ![Domain](https://img.shields.io/badge/Domain-Longevity%20Genomics-red) ![Lead](https://img.shields.io/badge/Lead%20Agent-ResA--01-purple)

---

## Executive Summary

Project Genome integrates personal genomic data into the Awaking OS research ecosystem using a **Compute-to-Data** paradigm — the AI comes to the data, not the other way around. This preserves participant privacy while enabling powerful population-level longevity insights.

The project targets key biological mechanisms of aging: telomere dynamics, epigenetic clocks, mitochondrial function, and polygenic risk scores for age-related diseases. All outputs are attested via DeSci protocols.

---

## 🎬 Project Video

[![Project Genome](https://img.shields.io/badge/▶%20Watch-Project%20Genome%20Deep%20Dive-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@AGICorporation)

> Related: [NIH NIA Longevity Research](https://www.nia.nih.gov/research) · [Compute-to-Data Protocol](https://docs.oceanprotocol.com/developers/compute-to-data)

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                  PROJECT GENOME PIPELINE                     │
│                                                              │
│  👤 PARTICIPANT DATA VAULT (local / sovereign)               │
│  • WGS (Whole Genome Sequencing) - 30x coverage              │
│  • Methylation array (Illumina EPIC 850k)                    │
│  • Transcriptome (RNA-seq)                                   │
│     ↓  Compute-to-Data (model goes to data)                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  RESEARCH AGENT (ResA-01)                            │   │
│  │  • Variant calling (GATK4 pipeline)                  │   │
│  │  • Epigenetic clock computation (Horvath/GrimAge)    │   │
│  │  • Polygenic risk score calculation                  │   │
│  │  • Differential expression analysis                  │   │
│  └──────────────────────────────────────────────────────┘   │
│     ↓  Anonymized aggregated features                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  SEMANTIC AGENT (SemA-01)                            │   │
│  │  • Cross-participant pattern detection               │   │
│  │  • Pathway enrichment analysis                       │   │
│  │  • Literature synthesis (PubMed RAG)                 │   │
│  └──────────────────────────────────────────────────────┘   │
│     ↓  Longevity insights + DeSci attestation               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  AGI-RAM KNOWLEDGE GRAPH                             │   │
│  │  • Biological pathway nodes                          │   │
│  │  • Variant-phenotype associations                    │   │
│  │  • Intervention candidate tracking                   │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

## Data Pipeline Diagram

```mermaid
graph TD
    DV[👤 Participant Data Vault<br/>WGS · Methylation · RNA-seq] --> |Compute-to-Data| RA

    subgraph RA [Research Agent ResA-01]
        VC[Variant Calling GATK4]
        EC[Epigenetic Clock]
        PRS[Polygenic Risk Score]
        DE[Differential Expression]
        VC --> EC --> PRS --> DE
    end

    RA --> |Anonymized Features| SA[Semantic Agent SemA-01]

    subgraph SA [Pattern Analysis]
        CP[Cross-Participant Patterns]
        PE[Pathway Enrichment]
        LS[Literature Synthesis RAG]
        CP --> PE --> LS
    end

    SA --> KG[(AGI-RAM Knowledge Graph)]
    KG --> ATT[DeSci Attestation]
    ATT --> PUB[Published Longevity Insights]
    KG --> EA[Executive Agent]
    EA --> |Intervention Candidates| DR[Drug/Therapy Recommendations]
```

---

## Technical Specifications

### Privacy-Preserving Data Interface

```python
from cryptography.fernet import Fernet
from typing import Optional
import hashlib

class SecureGenomicVault:
    """
    Implements Compute-to-Data: models execute inside the participant's
    secure enclave. Only aggregated, anonymized outputs leave the vault.
    """
    def __init__(self, participant_id: str, encryption_key: bytes):
        self.pid = hashlib.sha256(participant_id.encode()).hexdigest()[:16]
        self.cipher = Fernet(encryption_key)
        self._data: Optional[bytes] = None

    def load_genome(self, vcf_path: str) -> None:
        """Load and encrypt genomic data locally."""
        with open(vcf_path, 'rb') as f:
            raw = f.read()
        self._data = self.cipher.encrypt(raw)

    def compute_in_vault(self, model_fn, output_schema: dict) -> dict:
        """
        Execute model function inside vault. 
        Only outputs matching output_schema are released.
        """
        decrypted = self.cipher.decrypt(self._data)
        raw_output = model_fn(decrypted)
        # Strict output filtering — no raw sequences leave
        return {k: raw_output[k] for k in output_schema if k in raw_output}
```

### Epigenetic Clock Implementation

```python
import numpy as np
from sklearn.linear_model import ElasticNet

class GrimAgeCalculator:
    """
    Approximation of GrimAge epigenetic clock using CpG methylation beta values.
    Reference: Lu et al., 2019, Nature Aging
    """
    def __init__(self, cpg_sites: list[str], weights: np.ndarray):
        self.cpg_sites = cpg_sites   # ~1000 CpG loci
        self.weights = weights        # pre-trained GrimAge weights
        self.intercept = 65.82        # population baseline age

    def compute_biological_age(self, methylation_betas: np.ndarray) -> dict:
        """
        Args:
            methylation_betas: array of shape (n_cpg_sites,), values [0,1]
        Returns:
            dict with biological_age, delta_age, pace_of_aging
        """
        bio_age = self.intercept + np.dot(self.weights, methylation_betas)
        chronological_age = self._get_chronological_age()
        return {
            'biological_age': round(float(bio_age), 2),
            'delta_age': round(float(bio_age - chronological_age), 2),
            'pace_of_aging': round(float(bio_age / chronological_age), 3),
            'longevity_percentile': self._compute_percentile(bio_age)
        }
```

### Knowledge Graph Integration

```python
from typing import Literal

@dataclass
class GenomicKGNode:
    node_id: str
    node_type: Literal['variant', 'pathway', 'phenotype', 'intervention']
    gene_symbol: Optional[str]
    rsid: Optional[str]           # SNP identifier (e.g., rs429358 APOE)
    biological_age_delta: Optional[float]
    evidence_strength: float      # 0.0 - 1.0
    participant_count: int        # aggregate, never individual
    desci_attestation: str        # IPFS CID
    linked_pathways: list[str]    # e.g., ['mTOR', 'FOXO3', 'sirtuin']
```

---

## Key Research Targets

| Longevity Marker | Method | Target Variant/Locus |
|---|---|---|
| Telomere Length | qPCR / WGS | TERT, TERC promoter |
| Epigenetic Age | 850k Array | 1,000 CpG sites (GrimAge) |
| Mitochondrial Health | mtDNA copy number | MT-ND5, MT-CO1 |
| Inflammation | Proteomics + RNA-seq | IL-6, TNF-α, NF-κB |
| mTOR Pathway | Pathway analysis | MTOR, RPTOR, DEPTOR |
| FOXO3 Longevity SNP | GWAS | rs2764264, rs13217795 |
| APOE Alzheimer's Risk | Targeted genotyping | rs429358, rs7412 |

---

## Privacy & Ethics Framework

```
DATA SOVEREIGNTY ARCHITECTURE

Participant → [Sovereign Data Vault] → Compute-to-Data
                     ↑                          ↓
              Participant retains          Model Results Only
              full control & can          (No raw sequences)
              revoke access anytime              ↓
                                      DeSci Attestation
                                      (IPFS-pinned, signed)
```

- All participation is opt-in with granular consent controls.
- Zero raw sequences leave the participant's device.
- All aggregated findings published open-access under CC BY 4.0.
- Genetic counseling resources provided to all participants.

---

## Milestones

| Milestone | Target | Status |
|---|---|---|
| Privacy architecture design | Q2 2025 | ✅ Complete |
| Secure vault protocol v1 | Q3 2025 | 🔄 In Progress |
| Epigenetic clock integration | Q3 2025 | 🔄 In Progress |
| First 100 participant cohort | Q4 2025 | 📋 Planned |
| Longevity KG v1.0 (10k nodes) | Q1 2026 | 📋 Planned |
| First DeSci publication | Q2 2026 | 📋 Planned |

---

## Related Resources

- [DeSci & Knowledge Graph](DeSci-&-Knowledge-Graph)
- [Project Neuron](Project-Neuron)
- [Ethical Alignment Framework](Ethical-Alignment-Framework)
- [Insights Directory](insights/)
- [Project Roadmap](Project-Roadmap)