# News Topic Classification: Progress Report

*Date: December 8, 2026*

We **tuned our first model** and **trained three new ones**: two more that pick one label per article, and one that can give an article several labels.

All single-label models use the same data and the same split as before: **12,634** single-label articles, split **70% / 15% / 15%** into training (8,843), validation (1,895) and test (1,896) articles. So every model is tested on **the same 1,896 articles**. As before, we report **accuracy** (share of correct answers) and **macro-F1** (every class counts the same, so the small classes aren't ignored).

---

## 1. Tuning the first model (`baseline_model.ipynb`)

Our first model is **TF-IDF + Logistic Regression**. TF-IDF turns each article into scores for its most distinctive words and word pairs. Logistic regression learns a weight for every word and topic, and picks the topic with the highest total.

**What we tuned.** The model has one main setting, `C`. During training the model is penalized for giving words very large weights, so that it doesn't trust words that only appear by coincidence in a few training articles. `C` controls this:

- **small `C`**: strong penalty, so the model is cautious and relies only on very clear words;
- **large `C`**: weak penalty, so the model fits the training articles more closely.

Last time we used the default, `C = 1`. Now we tried several values, trained a model with each, and compared them on the **validation** set. The test set was not used for this choice.

| `C` | 1 (old default) | 3 | 10 | 30 | 100 |
|---|---:|---:|---:|---:|---:|
| Validation macro-F1 | 0.901 | 0.913 | 0.922 | 0.927 | **0.930** |

We chose `C = 100`. It is the largest value we tried, but the gain is already levelling off (+0.003 from 30 to 100), so larger values would change little.

| | Before (`C = 1`) | After (`C = 100`) |
|---|---:|---:|
| Validation macro-F1 | 0.901 | 0.930 |
| 5-fold cross-validation macro-F1 | 0.901 ± 0.005 | 0.924 ± 0.006 |
| **Test accuracy** | 0.906 | **0.935** |
| **Test macro-F1** | 0.880 | **0.917** |
| Test mistakes (of 1,896) | 178 | 123 |

**One setting gave almost 4 points of macro-F1.** TF-IDF values are small numbers, so with the default `C` the model was held back too much. The weak classes gained the most: *politics & society* went from 0.782 to **0.874** and *business & finance* from 0.830 to **0.881**.

---

## 2. New models

### 2.1 Linear SVM (`svm_model.ipynb`)

A **Support Vector Machine** gets exactly the same TF-IDF word scores as the first model. Only the classifier is different. Logistic regression estimates how likely each topic is. An SVM instead looks for the boundary between topics that leaves the **widest possible gap** between them.

The SVM has the same kind of `C` setting. We tried four values on validation and picked `C = 1.0`.

| `C` | 0.1 | 0.3 | 1.0 | 3.0 |
|---|---:|---:|---:|---:|
| Validation macro-F1 | 0.905 | 0.923 | **0.932** | 0.932 |

| Evaluation | Accuracy | Macro-F1 |
|---|---:|---:|
| **Test set** | **0.938** | **0.918** |

The SVM made **118 mistakes** on the 1,896 test articles.

### 2.2 DistilBERT (`distilbert_model.ipynb`)

The TF-IDF models only count words and word pairs, and ignore the order of the text. **DistilBERT** is a pre-trained **transformer**, a smaller, faster version of Google's BERT. It reads words in order and understands each word **in the context of the words around it**. For example, it can tell "a football club's finances" apart from "football".

DistilBERT was already trained on a large amount of general English text. We **fine-tuned** it: we added a small output layer for our 8 labels and trained the whole model a little further on our training articles. Training ran for **3 epochs**. After each pass we checked the validation score and kept the best version.

| Epoch | Validation accuracy | Validation macro-F1 |
|---:|---:|---:|
| 1 | 0.925 | 0.908 |
| 2 | 0.945 | 0.929 |
| 3 | 0.948 | 0.933 |

| Evaluation | Accuracy | Macro-F1 |
|---|---:|---:|
| **Test set** | **0.936** | **0.915** |

DistilBERT made **122 mistakes** on the test articles.

**One limitation.** DistilBERT can read at most **512 tokens**. A token is a word or a piece of a word. **64% of our articles are longer** and lose their ending. The title and the first paragraphs are always kept, and in news articles these usually say what the story is about. The TF-IDF models read every word and score about the same, which suggests the missing endings don't matter much.

### 2.3 Multi-label model (`multilabel_model.ipynb`)

**Why.** 2,761 articles belong to **two or more** topics, for example a story about a footballer's business deal. Our single-label models leave these out. This model is trained on **all 15,395 articles** and may give one article several labels.

**What it is.** **One-vs-rest Logistic Regression.** Instead of one model choosing among 8 topics, there are **8 small yes/no models**, one per topic: "is this article about sports?", "is it about health?", and so on. An article gets every label whose model says "yes". All eight use the same TF-IDF features as the first model.

**Tuning.** Two things were chosen on the validation set:

1. **`C`**, the same setting as in the first model, shared by all eight yes/no models. The best value was again `C = 100`. Validation macro-F1 went from 0.837 at `C = 1` to 0.870.
2. **A cut-off for each label.** Each yes/no model gives a probability. Instead of a fixed 50% cut-off, the best cut-off was chosen separately for each label (between 30% and 50%). If no label passes its cut-off, the article gets the single most likely label, because every article has at least one topic.

**Data split.** The single-label articles were split exactly as for the other models, so the same 1,896 test articles are included. The multi-label articles were split 70/15/15 separately and added to each part. The test set has **2,311 articles** (1,896 single-label + 415 multi-label).

**How it is measured.** With several labels per article, "correct" is not a simple yes or no, so we use several measures:

- **Micro-F1**: counts every single yes/no decision equally, so big labels like sports have more influence.
- **Macro-F1**: the average over the 8 labels, so each label counts the same.
- **Subset accuracy**: the share of articles where the *whole* set of labels is exactly right. This is the strictest measure.
- **Hamming loss**: the share of the 8 yes/no decisions per article that are wrong. Lower is better.

| Evaluation (test, 2,311 articles) | Score |
|---|---:|
| Micro-F1 | 0.881 |
| Macro-F1 | 0.863 |
| Subset accuracy | 0.776 |
| Hamming loss | 0.037 |

| Label | F1 |
|---|---:|
| sports | 0.975 |
| technology | 0.919 |
| science & nature | 0.907 |
| lifestyle | 0.876 |
| health | 0.865 |
| entertainment & culture | 0.849 |
| business & finance | 0.790 |
| politics & society | 0.723 |

**What we see:**
* **Single-label articles.** If we take only the most likely label, the model scores **accuracy 0.928 / macro-F1 0.905** on the 1,896 single-label test articles. That is only about 1 point below the single-label models, even though its training also included the harder boundary articles.
* **Multi-label articles.** The full set of labels is exactly right for **50.4%** of them. Often the model finds one of the correct labels but **misses the second one**.
* **Weakest labels.** *Business & finance* and *politics & society* are the hardest. These are the labels that most often appear together with other topics.

---

## 3. Comparison

### Single-label models (same 1,896 test articles)

| Model | Accuracy | Macro-F1 | Mistakes |
|---|---:|---:|---:|
| **TF-IDF + Logistic Regression** | **0.935** | **0.917** | **123** |
| **TF-IDF + Linear SVM** | **0.938** | **0.918** | **118** |
| **DistilBERT** | **0.936** | **0.915** | **122** |
| Multi-label model, most likely label only | 0.928 | 0.905 | – |

F1 per class (best in bold):

| Label | Logistic Regression | Linear SVM | DistilBERT |
|---|---:|---:|---:|
| sports | 0.982 | 0.984 | **0.985** |
| technology | 0.964 | **0.968** | 0.964 |
| science & nature | 0.938 | **0.951** | 0.939 |
| entertainment & culture | 0.932 | **0.934** | 0.924 |
| health | 0.900 | 0.903 | **0.904** |
| lifestyle | 0.863 | 0.872 | **0.875** |
| business & finance | 0.881 | 0.879 | **0.889** |
| politics & society | **0.874** | 0.849 | 0.843 |


---

## 4. Next Steps

1. **Move all the code into notebook(s).** The data download, export and cleaning steps are still separate Python scripts.
2. **Prepare conclusions and the final report.**
