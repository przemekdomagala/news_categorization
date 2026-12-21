# News Topic Classification

A data mining project: from the title and body of an English news article we predict its topic (8 topic groups).
The data is a dataset of articles we collected from [FreeNewsAPI](https://www.freenewsapi.io/).

## Contents

| File | What it does |
|---|---|
| `data/articles.csv` | the collected dataset (17,046 articles), the starting point |
| `00_data_preparation.ipynb` | data exploration, text cleaning, length filter, merging duplicates, mapping 63 API topics onto 8 labels; writes `data/clean/articles.csv` and `data/clean/articles_single.csv` |
| `01_baseline_model.ipynb` | TF-IDF + logistic regression (baseline, tuning) |
| `02_svm_model.ipynb` | TF-IDF + linear SVM |
| `03_distilbert_model.ipynb` | fine-tuned DistilBERT |
| `04_multilabel_model.ipynb` | multi-label model |
| `raport.md` | description of the results |

Every notebook is also exported to HTML (the same file name with the `.html` extension).

## Running

You need [uv](https://docs.astral.sh/uv/getting-started/installation/), which downloads Python and the dependencies:

```bash
uv sync
```

Run the notebooks in numerical order, from the project directory. `00` must run first, because it creates the files
the other notebooks read. `03` (DistilBERT) should be run on a GPU.

Export to HTML:

```bash
uvx --from nbconvert --with ipython jupyter-nbconvert --to html 00_data_preparation.ipynb 01_baseline_model.ipynb 02_svm_model.ipynb 03_distilbert_model.ipynb 04_multilabel_model.ipynb
```

## Data

`data/articles.csv` was exported from the database we downloaded through the API. That export already dropped bodies
shorter than 200 characters, identical bodies, and articles with no topic. All further processing is in
`00_data_preparation.ipynb`.

The API terms of use allow research and academic use, but forbid republishing full articles.
Do not publish the dataset, for example in a public repository (`data/` is in `.gitignore`).
