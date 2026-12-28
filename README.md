# MushSafe AI | Mushroom classification

A comparison of four classifiers on 8,124 records with 22 categorical features. The notebook explores how well each model reproduces the dataset's edible and poisonous labels.

**For machine learning practice only. Never use this model to decide whether a mushroom is safe to eat.**

[Notebook](MushSafe_AI.ipynb) · [Project report](MushSafe_AI_Report.pdf) · [Dataset](mushrooms.csv) · [Libraries](libraries.txt)

## Results from the saved run

The stratified split used 6,499 training rows and 1,625 test rows with a random seed of 42.

| Model | Accuracy | F1 score |
| --- | ---: | ---: |
| Random forest | 100.00% | 1.0000 |
| K-nearest neighbors | 99.69% | 0.9968 |
| Neural network | 99.57% | 0.9955 |
| Logistic regression | 95.51% | 0.9531 |

The random forest classified every row in this test split correctly. The evaluation does not measure performance on unfamiliar species, incomplete observations or field identification. The neural network also uses the test split for validation, so a separate validation set would improve the comparison.

## Explore the notebook

1. Open the notebook in Colab and upload `mushrooms.csv` to `/content`.
2. Run the data checks and classical models, then inspect the neural network's learning curves and comparison table.
3. The architecture diagram requires Graphviz and pydot. The optional Gradio demo retrains a separate random forest on the full dataset.

The reported scores come from the evaluation cells, before the demo is trained.
