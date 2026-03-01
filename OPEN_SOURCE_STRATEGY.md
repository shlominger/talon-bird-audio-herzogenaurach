# 🌿 TALON Bird Audio - Open Source Strategy
# Erstellt von KIMI SENIOR am 1. März 2026

## 1. GitHub Repository Struktur

```
talon-herzogenaurach-bird-audio/
├── README.md
├── LICENSE (CC0)
├── data/
│   ├── raw/                    # Original Aufnahmen (.wav)
│   ├── processed/              # Spektrogramme & Clips
│   └── metadata/               # Detections & Species Data
├── notebooks/                  # Jupyter Notebooks
├── scripts/                    # Data preprocessing
├── models/                     # ML checkpoints
└── docs/                       # Dokumentation
```

## 2. HuggingFace Dataset

```python
from huggingface_hub import DatasetCard

dataset_card = DatasetCard.load("talon/bird-audio-herzogenaurach")
dataset_card.data_files = {
    "train": "data/processed/train.jsonl",
    "validation": "data/processed/val.jsonl",
    "test": "data/processed/test.jsonl"
}
```

## 3. Referenz-Datenquellen

### A. GBIF (Global Biodiversity Information Facility)
- https://www.gbif.org/
- API: https://api.gbif.org/v1/
- Lizenz: CC-BY 4.0

### B. iNaturalist Deutschland
- https://de.inaturalist.org/
- API: https://api.inaturalist.org/v1/observations.json
- Lizenz: CC BY-NC 4.0

### C. NABU Datensätze
- https://www.nabu.de

## 4. Lizenz-Empfehlung: CC0 (Public Domain)

## 5. Nächste Schritte

1. ✅ Archive-Struktur erstellen
2. ✅ README.md schreiben
3. ✅ Spektrogramme exportieren
4. ✅ Audio-Clips extrahieren
5. ⏳ HuggingFace Dataset erstellen
6. ⏳ GitHub Repo vorbereiten
7. ⏳ Metadata für GBIF/iNaturalist exportieren
