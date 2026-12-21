# Kategoryzacja artykułów prasowych

Projekt data mining: na podstawie tytułu i treści angielskiego artykułu przewidujemy jego kategorię (8 grup tematycznych).
Dane to zebrany przez nas zbiór artykułów z [FreeNewsAPI](https://www.freenewsapi.io/).

## Zawartość

| Plik | Co robi |
|---|---|
| `data/articles.csv` | zebrany zbiór danych (17 046 artykułów), punkt wyjścia |
| `00_data_preparation.ipynb` | eksploracja danych, czyszczenie tekstu, filtr długości, scalanie duplikatów, mapowanie 63 topiców API na 8 etykiet; zapisuje `data/clean/articles.csv` i `data/clean/articles_single.csv` |
| `01_baseline_model.ipynb` | TF-IDF + regresja logistyczna (model bazowy, strojenie) |
| `02_svm_model.ipynb` | TF-IDF + liniowy SVM |
| `03_distilbert_model.ipynb` | fine-tuning DistilBERT |
| `04_multilabel_model.ipynb` | model wieloetykietowy |
| `raport.md` | opis wyników |

Każdy notatnik jest też wyeksportowany do HTML (ten sam plik z rozszerzeniem `.html`).

## Uruchomienie

Wymagany [uv](https://docs.astral.sh/uv/getting-started/installation/), który sam pobierze Pythona i zależności:

```bash
uv sync
```

Notatniki uruchamiamy w kolejności numerów, z katalogu projektu. `00` musi być pierwszy, bo tworzy pliki,
z których korzystają pozostałe. `03` (DistilBERT) najlepiej uruchamiać na GPU.

Eksport do HTML:

```bash
uvx --from nbconvert --with ipython jupyter-nbconvert --to html 00_data_preparation.ipynb 01_baseline_model.ipynb 02_svm_model.ipynb 03_distilbert_model.ipynb 04_multilabel_model.ipynb
```

## Dane

`data/articles.csv` powstał z bazy pobranej przez API. Już przy tym eksporcie odrzucone zostały treści krótsze
niż 200 znaków, identyczne treści oraz artykuły bez topicu. Dalsza obróbka jest w `00_data_preparation.ipynb`.

Regulamin API dopuszcza użycie badawcze i akademickie, ale zakazuje republikowania pełnych artykułów.
Nie publikuj zbioru, np. w publicznym repozytorium (`data/` jest w `.gitignore`).
