# Iris Dataset Machine Learning Notebook

This project is a Jupyter notebook-based introduction to NumPy, basic linear algebra, exploratory data analysis, and multiclass classification with the classic Iris dataset.

## Dataset

The notebook uses `sklearn.datasets.load_iris()`, which provides:

- 150 flower samples
- 50 samples from each of three species
- 4 numeric feature columns

| Feature | Description |
|---|---|
| `sepal length (cm)` | Sepal length in centimeters |
| `sepal width (cm)` | Sepal width in centimeters |
| `petal length (cm)` | Petal length in centimeters |
| `petal width (cm)` | Petal width in centimeters |

The target classes are:

- `0`: setosa
- `1`: versicolor
- `2`: virginica

## What the Notebook Contains

1. NumPy examples for arrays, matrix multiplication, and mean calculation.
2. Loading the Iris data and converting it into a pandas DataFrame.
3. Printing feature names, target names, the shape of `X`, and class information.
4. Creating a Seaborn pair plot to visualize relationships between features.
5. Splitting the data into training and test sets with stratification.
6. Training and comparing three classification models.
7. Reporting test accuracy, macro F1-score, and 5-fold cross-validation accuracy.

## Data Split

The notebook uses `train_test_split` with these settings:

- 80% training data: 120 samples
- 20% test data: 30 samples
- `random_state=42`
- `stratify=y` to preserve the class balance in both splits

## Models Compared

The notebook trains the following scikit-learn classifiers:

| Model | Configuration |
|---|---|
| Logistic Regression | `max_iter=1000`, `random_state=42` |
| Decision Tree | `random_state=42` |
| Random Forest | 100 estimators, `random_state=42` |

## Results

The notebook's recorded comparison output is:

| Model | Test Accuracy | Macro F1-Score | 5-Fold CV Accuracy |
|---|---:|---:|---:|
| Logistic Regression | 96.67% | 96.66% | 97.33% |
| Decision Tree | 93.33% | 93.33% | 95.33% |
| Random Forest | 90.00% | 89.97% | 96.67% |

In this run, Logistic Regression produced the strongest test accuracy and macro F1-score. These values may vary with environment or library-version behavior if the notebook is rerun.

## Notebook Structure

The main workflow is:

```python
iris = load_iris()
X = iris.data
y = iris.target

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
    stratify=y,
)

models = {
    "Logistic Regression": LogisticRegression(max_iter=1000, random_state=42),
    "Decision Tree": DecisionTreeClassifier(random_state=42),
    "Random Forest": RandomForestClassifier(n_estimators=100, random_state=42),
}
```

For each model, the notebook:

1. Fits the model on `X_train` and `y_train`.
2. Generates predictions with `model.predict(X_test)`.
3. Calculates test accuracy and macro F1-score.
4. Calculates 5-fold cross-validation accuracy with `cross_val_score`.

## Key Libraries

- NumPy
- pandas
- Matplotlib
- Seaborn
- scikit-learn

## Running the Notebook

Install the required packages:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Start Jupyter and open `Untitled.ipynb`:

```bash
jupyter notebook
```

Run all cells from the beginning to reproduce the data exploration and model comparison.
