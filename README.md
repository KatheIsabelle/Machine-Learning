# Machine Learning

Assignments and final project for the **Machine Learning** course of the Graduate Program in Computing at the Federal University of Pelotas (UFPel), Brazil. Each folder contains the implementation notebook (`.ipynb`, developed in Google Colab) and the corresponding PDF report.

## Structure

```
.
├── TAREFA 1, 2, 3/
├── Naive_Bayes/
├── TAREFA 5/
└── Trabalho-final/
```

## Contents

| Folder | Topic | Technique / Data |
|---|---|---|
| `TAREFA 1, 2, 3/` | Fruit classification and linear classifier | Fixed rules, Decision Tree, Perceptron |
| `Naive_Bayes/` | Text classification | Multinomial Naïve Bayes + TF-IDF, 20 Newsgroups |
| `TAREFA 5/` | Decision tree implemented from scratch | ID3 algorithm, NPHA dataset (UCI) |
| `Trabalho-final/` | OCR for children's handwriting in Virtual Reality | EasyOCR vs. TrOCR, EMNIST |

---

### `TAREFA 1, 2, 3/`

**Tasks 1 and 2: fruit classification**
- Rule-based classifier using fixed ranges for mass, width, weight and color, with a 5% tolerance.
- Evaluation on the test set: 25% accuracy (50/200). Only the *mandarin* class was classified correctly.
- Training and evaluation of a Decision Tree (scikit-learn) on the same dataset, with additional validation via K-Fold (5 folds) and Bootstrapping.

**Task 3: linear classifier**
- Perceptron implemented by hand (NumPy) and applied to the `dogs_cats.csv` dataset.
- Decision boundary visualization and evaluation with confusion matrix and accuracy.

| File | Description |
|---|---|
| `APREND. MAQUINA - TAREFA 1 & 2 [FRUTAS].ipynb` | Notebook: fixed rules and Decision Tree |
| `25201832 - TAR. 2 APRENDIZADO DE MÁQUINA.pdf` | Task 2 report (model evaluation) |
| `APREND. MAQUINA - TAREFA 3 [25201832] .ipynb` | Notebook: Perceptron |
| `25201832 - TAR. 3 APRENDIZADO DE MÁQUINA.pdf` | Task 3 report (linear classifier) |

### `Naive_Bayes/`

Text classifier using **Multinomial Naïve Bayes** on the **20 Newsgroups** dataset (~18k documents, 20 categories).
- 80% train / 20% test split, TF-IDF vectorization.
- Metrics: accuracy ≈ 0.88 and macro/weighted F1 ≈ 0.87.
- Analyses: most important words per class, misclassified samples, and document distribution per class.

| File | Description |
|---|---|
| `25201832_Naïve_Bayes_APR_DE_MÁQUINA.ipynb` | Notebook with the implementation |
| `25201832-Naïve Bayes-RELATÓRIO.pdf` | Report (methodology, results and conclusions) |

### `TAREFA 5/`

Implementation of the **ID3** algorithm (decision tree based on entropy and information gain), including preprocessing and exploratory analysis of the **NPHA** dataset (UCI Machine Learning Repository). The report discusses the depth of the resulting tree and the dataset's biases.

| File | Description |
|---|---|
| `APREND. MAQUINA - TAREFA 5 [ID3].ipynb.ipynb` | Notebook with ID3 and tree visualization (Graphviz) |
| `25201832 _ 25201833 - TAR. 5 [APRENDIZADO DE MAQ.].pdf` | Task 5 report |

### `Trabalho-final/`

**Intelligent Writing in Virtual Reality: A Machine Learning Approach with BDI Architecture Perspectives.**

Extends a Virtual Reality educational application with **OCR** models to automatically assess children's handwriting. Two approaches were compared:
- **EasyOCR**, based on convolutional and recurrent networks, trained with EMNIST data;
- **TrOCR**, based on Transformers, used pre-trained.

Performance is measured with similarity metrics between the recognized text and the reference (`SequenceMatcher` and Levenshtein distance), on synthetic data and real handwritten images. Transformer-based models proved more robust in real-world scenarios. The work also discusses future integration with a pedagogical agent based on the BDI architecture.

| File | Description |
|---|---|
| `[APRENDIZADO DE MAQUINA] TRABALHO FINAL.ipynb` | Notebook with the experiments (EasyOCR and TrOCR) |
| `APREND. DE MÁQUINA - TRABALHO FINAL.pdf` | Full paper (17 pages) |
| `APREND. DE MÁQUINA - TRABALHO FINAL [ARTIGO].pdf` | Presentation slides |

## Technologies

Python, Google Colab, NumPy, Pandas, Matplotlib, Seaborn, scikit-learn, Graphviz, PyTorch, torchvision, Transformers (Hugging Face), EasyOCR.

## Authors

Kathe Isabelle de Souza Beserra and Louise Queiroz da Silva Bezerra (Task 5 and Final Project done as a pair).
Course taught by Prof. Ulisses, PPGC/UFPel.
