# 🦗 InsectSet459 — Acoustic Insect Classification

![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)
![PyTorch Lightning](https://img.shields.io/badge/PyTorch-Lightning-792EE5?style=flat&logo=pytorch&logoColor=white)
![Hugging Face Transformers](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?style=flat&logo=huggingface&logoColor=white)
![Audio processing with librosa](https://img.shields.io/badge/Audio-librosa-4C9A2A?style=flat)

This project was developed for the **MLSP course at Université Laval**. We compare **AVES**, **CLAP**, and **InsectEffNet** on the task of identifying 459 insect species from audio recordings.

With InsectEffNet, we also explore whether preserving higher frequencies helps distinguish species.

---

## 📚 References

**Dataset** · Faiß, Stowell & Ghani (2026). [A dataset of insect sounds from 459 species for bioacoustic machine learning](https://doi.org/10.1038/s41597-026-07123-4). *Scientific Data*.

---

## 🏛️ Project architecture

```text
Experiments-InsectSet459/
├── AVES/
│   ├── notebooks/          # Seven notebooks from data preparation to evaluation
│   └── resultats/          # Predictions, scores, and experiment settings
└── CLAP-InsectEffNet/
    ├── InsectCLAP*.ipynb     # CLAP at 48 kHz
    └── InsectEffNet*.ipynb   # InsectEffNet at 44.1, 96, and 192 kHz
└── Ganchev/
    └── H_Ganchev.ipynb/    # Ganchev experimentation
```

---

## 💻 Tools and libraries

| Tools | Purpose |
| --- | --- |
| Python, Jupyter | Run and document experiments |
| PyTorch, Lightning, Hugging Face Transformers | Train and fine-tune models |
| librosa, SoundFile, torch-audiomentations | Load, process, and augment audio |
| NumPy, pandas, scikit-learn, Matplotlib | Evaluate models and visualize results |
