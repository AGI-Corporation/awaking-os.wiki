# 🐋 Project Neuron

> **Mapping the Neural Language of the Ocean**

![Status](https://img.shields.io/badge/Status-Active-brightgreen) ![Phase](https://img.shields.io/badge/Phase-1%20Data%20Collection-blue) ![Domain](https://img.shields.io/badge/Domain-Bioacoustics-teal) ![Lead](https://img.shields.io/badge/Lead%20Agent-BioA--01-purple)

---

## Executive Summary

Project Neuron is Awaking OS's flagship bioacoustic research initiative. Its mission is to map, classify, and ultimately decode the communication patterns of cetaceans — primarily bottlenose dolphins, humpback whales, and sperm whales — using a multi-agent AI pipeline integrated with the DeSci Knowledge Graph.

The long-term goal is to contribute to **interspecies communication research** by building the first open, verifiable, AI-assisted cetacean language corpus.

---

## 🎬 Project Video

[![Project Neuron Overview](https://img.shields.io/badge/▶%20Watch-Project%20Neuron%20Overview-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@AGICorporation)

> Related reading: [The Biology of Cetacean Communication](https://oceanservice.noaa.gov/facts/whalesounds.html) · [Bioacoustics Research](https://www.birds.cornell.edu/ccb/research/bioacoustics/)

---

## System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                   PROJECT NEURON PIPELINE                    │
│                                                              │
│  🎙️ HYDROPHONE ARRAY                                        │
│     ↓  Raw audio (WAV, 96kHz)                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  BIOTIC AGENT (BioA-01)                              │   │
│  │  • Noise reduction & band-pass filtering             │   │
│  │  • Spectrogram generation (STFT / Mel-scale)         │   │
│  │  • Click train isolation (sperm whale echolocation)  │   │
│  │  • Whistle contour extraction (dolphin signature)    │   │
│  └──────────────────────────────────────────────────────┘   │
│     ↓  Structured acoustic features                         │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  SEMANTIC AGENT (SemA-03)                            │   │
│  │  • Pattern clustering (UMAP + HDBSCAN)               │   │
│  │  • Temporal sequence modeling (Transformer)          │   │
│  │  • Context annotation & tagging                      │   │
│  └──────────────────────────────────────────────────────┘   │
│     ↓  Labeled acoustic events                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  AGI-RAM KNOWLEDGE GRAPH                             │   │
│  │  • Store attested sound events as KG nodes           │   │
│  │  • Link to behavioral context (feeding, mating, pod) │   │
│  │  • DeSci attestation for each verified event         │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

## Data Flow Diagram

```mermaid
graph TD
    H[🎙️ Hydrophone Array] --> |Raw WAV Audio| BA[Biotic Agent BioA-01]
    
    subgraph BioA [Signal Processing]
        BA --> NR[Noise Reduction]
        NR --> SG[Spectrogram Generation]
        SG --> CE[Click/Whistle Extraction]
    end
    
    CE --> |Acoustic Features| SA[Semantic Agent SemA-03]
    
    subgraph SemA [Pattern Analysis]
        SA --> CL[Clustering UMAP+HDBSCAN]
        CL --> TM[Temporal Modeling]
        TM --> ANN[Context Annotation]
    end
    
    ANN --> |Labeled Events| KG[(AGI-RAM Knowledge Graph)]
    KG --> AT[DeSci Attestation]
    AT --> PUB[Published Dataset]
    KG --> RA[Research Agent ResA-02]
    RA --> HYP[New Hypotheses]
    HYP --> BA
```

---

## Technical Specifications

### Signal Processing Pipeline

```python
import numpy as np
import librosa
from dataclasses import dataclass

@dataclass
class AcousticEvent:
    species: str          # 'bottlenose', 'humpback', 'sperm'
    event_type: str       # 'whistle', 'click', 'song', 'burst'
    duration_ms: float
    frequency_range: tuple[float, float]  # Hz
    amplitude_db: float
    timestamp: str        # ISO 8601
    hydrophone_id: str
    confidence: float     # 0.0 - 1.0
    agent_id: str         # which BioA instance processed

class NeuronSignalProcessor:
    def __init__(self, sample_rate: int = 96000):
        self.sr = sample_rate
        self.n_fft = 2048
        self.hop_length = 512

    def extract_spectrogram(self, audio: np.ndarray) -> np.ndarray:
        """Generate mel-spectrogram from raw audio."""
        mel = librosa.feature.melspectrogram(
            y=audio, sr=self.sr,
            n_mels=128, fmax=48000
        )
        return librosa.power_to_db(mel, ref=np.max)

    def isolate_clicks(self, audio: np.ndarray) -> list[AcousticEvent]:
        """Isolate sperm whale click trains using energy thresholding."""
        # Band-pass filter: 2kHz - 30kHz for sperm whale clicks
        filtered = self._bandpass(audio, 2000, 30000)
        peaks = self._detect_energy_peaks(filtered)
        return [self._classify_click(p) for p in peaks]

    def extract_whistle_contours(self, spectrogram: np.ndarray) -> list:
        """Extract dolphin signature whistle frequency contours."""
        # Ridge detection on spectrogram for continuous frequency modulation
        ridges = self._detect_ridges(spectrogram, freq_range=(4000, 20000))
        return [self._smooth_contour(r) for r in ridges]
```

### ML Classification Model

```python
import torch
import torch.nn as nn

class CetaceanClassifier(nn.Module):
    """
    Transformer-based classifier for cetacean acoustic events.
    Input: mel-spectrogram patches (128 x T)
    Output: species + event_type + behavioral_context
    """
    def __init__(self, n_species=3, n_event_types=6, embed_dim=256):
        super().__init__()
        self.patch_embed = nn.Conv2d(1, embed_dim, kernel_size=(16, 16), stride=(16, 8))
        self.transformer = nn.TransformerEncoder(
            nn.TransformerEncoderLayer(d_model=embed_dim, nhead=8, batch_first=True),
            num_layers=6
        )
        self.species_head = nn.Linear(embed_dim, n_species)
        self.event_head = nn.Linear(embed_dim, n_event_types)
        self.context_head = nn.Linear(embed_dim, 8)  # behavioral contexts

    def forward(self, x):
        patches = self.patch_embed(x).flatten(2).transpose(1, 2)
        encoded = self.transformer(patches).mean(dim=1)
        return {
            'species': self.species_head(encoded),
            'event_type': self.event_head(encoded),
            'context': self.context_head(encoded)
        }
```

---

## Dataset Schema

```json
{
  "event_id": "NEU-2025-001-0001",
  "species": "tursiops_truncatus",
  "event_type": "signature_whistle",
  "duration_ms": 847,
  "frequency_range_hz": [6200, 14800],
  "peak_frequency_hz": 9400,
  "amplitude_db": -42.3,
  "behavioral_context": "social_greeting",
  "pod_size_estimate": 7,
  "gps_location": {"lat": 36.89, "lon": -121.97},
  "timestamp": "2025-06-14T14:22:37Z",
  "hydrophone_id": "HY-MOB-03",
  "confidence": 0.94,
  "processed_by": "BioA-01-v2.1",
  "desci_attestation": "ipfs://QmXyz...",
  "kg_node_id": "node:NEU:001:0001"
}
```

---

## Milestones

| Milestone | Target | Status |
|---|---|---|
| Hydrophone deployment protocol | Q1 2025 | ✅ Complete |
| Signal processing pipeline v1 | Q2 2025 | ✅ Complete |
| First 10,000 labeled events | Q3 2025 | 🔄 In Progress |
| Cetacean classifier v1.0 | Q3 2025 | 🔄 In Progress |
| DeSci attestation integration | Q4 2025 | 📋 Planned |
| 100,000 event corpus | Q1 2026 | 📋 Planned |
| First interspecies pattern paper | Q2 2026 | 📋 Planned |

---

## Related Resources

- [Biotic Agent Documentation](agents/)
- [DeSci & Knowledge Graph](DeSci-&-Knowledge-Graph)
- [Project Genome](Project-Genome)
- [Insights Directory](insights/)
- [Project Roadmap](Project-Roadmap)