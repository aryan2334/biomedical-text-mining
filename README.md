# Biomedical Text Mining

Jupyter notebooks for biomedical NLP: named-entity recognition (NER), relation extraction (RE), and retrieval experiments on corpora such as **BC5CDR** and **BioRED**, using **transformers**, **scispacy**, and related tooling.

## Contents

| Notebook | Focus |
|----------|--------|
| `btm-project.ipynb` | Main exploration pipeline (data, models, evaluation) |
| `ner-revised-bc5cdr.ipynb` / `ner-revised-biored.ipynb` | NER experiments |
| `re-revised-bc5cdr.ipynb` / `re-revised-biored.ipynb` | Relation extraction |
| `Retrieval.ipynb` | Retrieval experiments |

## Setup

1. Python 3.9+ recommended.
2. Install dependencies as needed in each notebook (e.g. `transformers`, `torch`, `scispacy`, `datasets`, `bioc`, etc.). The main notebook includes example `pip install` lines for scispacy models (e.g. BC5CDR NER).
3. **Data paths**: `btm-project.ipynb` was written with Kaggle-style paths (`/kaggle/input/...`). Adjust paths to your local CSV or Hugging Face / Biocreative data locations before running.

## License

Add a license file if you plan to share this repository publicly.
