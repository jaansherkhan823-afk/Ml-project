# AI-101 Machine Learning Assignment — Three Data Modalities

| Field | Value |
|---|---|
| Student name | [Student Name] |
| Roll number | [RollNo] |
| Section | [Section] |
| Instructor | Dr. Muhammad Awais |

## Graded tasks

| Pool | Task | Notebook | Report |
|---|---|---|---|
| A — Numerical | **A1** Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [report](A1_Breast_Cancer/report/) |
| B — Numerical + Text | **B3** Clothing Review Ratings | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [report](B3_Clothing_Reviews/report/) |
| C — Sequence-to-Sequence | **C3** Image Captioning | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [report](C3_Image_Captioning/report/) |

Bonus tasks: none.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

* **A1** downloads nothing: the data ships with scikit-learn.
* **B3** and **C3** need their datasets placed under `<task>/data/` — see each `data/README.md`.
* **A1** and **B3** were executed on a laptop CPU (≈ 1.5 min and ≈ 11 min).
* **C3** trains a CNN–LSTM model and was executed on Kaggle (Tesla T4 GPU); see `C3_Image_Captioning/data/README.md`
  for the Kaggle steps. Hardware and training time are printed in the notebook.

All notebooks fix the random seed (`SEED = 42`) and were executed top to bottom with outputs saved.

See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) for the AI-use statement.
