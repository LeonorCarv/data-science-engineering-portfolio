# Gradient Boosting with Adaptive Class Balancing

Practical assignment for the course **Introduction to Machine Learning and Knowledge Extraction**, Master in Data Science and Engineering (2026/2027).

| Name | Student number |
|---|---|
| Maria Leonor Soares Carvalho | 202307522 |
| Mariana Vale de Oliveira Coelho de Pinho | 202306234 |

## Summary

This project studies how Gradient Boosting for binary classification behaves on data with class imbalance. The algorithm was implemented from scratch in NumPy, with a second-order Taylor approximation and histogram-based split search.

Static weighting by inverse class frequency is the most common fix for imbalance, but it applies the same intensity throughout training. As an alternative, we propose **ABGB** (Adaptive Balanced Gradient Boosting), in which the weight of each class combines its frequency with how hard the model still finds it to learn, measured by the mean logistic loss of that class at each iteration.

ABGB turned out to be equivalent to static weighting, and a diagnostic showed why: the loss measured on the training set does not reflect how hard each class is on unseen data. Based on this and the following results, four further changes to the algorithm were tested.

| Version | Idea | Section |
|---|---|---|
| ABGB | Class weight adapted to the training loss of each class | 4 |
| ABGB-V | Same idea, with the loss measured on a held-out validation part | 8.1 |
| PRB-V | Minority weight steered towards equal precision and recall on a validation part | 8.2 |
| CAR | $L_2$ penalty of each node reduced according to its fraction of minority examples | 8.3 |
| RUS-GB | Each tree built on all minority examples and a random subset of the majority class | 8.4 |

All versions are compared with the original algorithm, static weighting and two baselines that tune the decision threshold, first on synthetic data in which only the degree of imbalance varies and then on the 35 binary data sets of the [OpenML-CC18](https://www.openml.org/search?type=study&study_type=task&id=99) benchmark.

## Main findings

* Class imbalance mainly affects the decisions of the model, not the ranking of the examples. All nine versions have practically the same ROC AUC (0.884 to 0.887) and PR AUC (0.766 to 0.770).
* Static weighting significantly improves balanced accuracy, G-mean, F1 and recall over the original algorithm, at a cost in precision.
* No version improves F1 or balanced accuracy significantly over static weighting. The versions differ in the point they choose on the trade-off between precision and recall: ABGB-V favours recall, PRB-V favours precision, and RUS-GB gives the best ranking and the fastest training.
* The starting hypothesis, that the minority class becomes easier as training progresses, is refuted: when measured on unseen data, the minority class is always harder than the majority class.

## Repository structure

```
.
├── notebook.ipynb           implementation, experiments and analysis
├── presentation/
│   ├── iacec_presentation.pptx   slides (source)
│   └── iacec_presentation.pdf    slides (submitted version)
├── environment.yml          conda environment
├── requirements.txt         required libraries (pip)
├── results/                 per-fold metrics (created when the notebook runs)
└── figures/                 plots used in the presentation (created when the notebook runs)
```

The `data/` folder is created on the first run with the data sets downloaded from OpenML and is not tracked in the repository.

## Notebook structure

1. Introduction
2. The Gradient Boosting algorithm
3. Class imbalance and the behaviour of the algorithm
4. Proposal: adaptive class balancing (ABGB)
5. Implementation
6. Controlled experiment with synthetic data
7. Empirical study on OpenML-CC18
8. Approaches derived from the results (ABGB-V, PRB-V, CAR, RUS-GB and global comparison)
9. Conclusions and future work
10. References
11. Appendix: results per data set

## How to run

With Anaconda (recommended):

```bash
conda env create -f environment.yml
conda activate iacec
jupyter notebook notebook.ipynb
```

With pip:

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

Run all cells in order. The first run needs an internet connection to download the data from OpenML. A full run from scratch takes several hours, and progress bars show how many data sets are left in each experiment. Results are saved to `results/` as they are computed, so an interrupted run resumes where it stopped, and a run with the `results/` folder already present only reads the saved results and takes a few minutes.

## Methodology

* Cross-validation with the 10 official folds of each OpenML task.
* Fixed hyperparameters, identical for all versions (100 trees, learning rate 0.1, maximum depth 3). The parameters of each version were set before the experiments and not tuned.
* The adaptive versions and the threshold baselines use the same stratified 80/20 split of each training partition.
* Metrics focused on the minority class (balanced accuracy, G-mean, F1, precision, recall, ROC AUC and PR AUC).
* Friedman and Nemenyi tests and Wilcoxon signed-rank test with Holm correction, following Demšar (2006).