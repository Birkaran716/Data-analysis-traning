# Data Analysis & Machine Learning Training

A portfolio of Python, data analysis and introductory machine-learning exercises completed during training.

## Repository contents

| File | Description |
|---|---|
| `Task 1.ipynb` | Diabetes dataset exercise: data preparation, scaling, KNN and Logistic Regression |
| `Task 2.py.ipynb` | Breast cancer dataset exercise: classification models and evaluation |
| `assignment 1.pdf` | Supporting training assignment |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Excludes local Python/Jupyter files and virtual environments |

## Skills demonstrated

- **Data handling:** NumPy and Pandas
- **Preprocessing:** train/test split and feature standardisation
- **Machine learning:** K-Nearest Neighbours, Logistic Regression, Decision Tree, Support Vector Machine and Random Forest
- **Evaluation:** accuracy, precision, recall, F1-score, confusion matrix and classification report
- **Tools:** Python, Jupyter Notebook and Google Colab

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Birkaran716/Data-analysis-traning.git
cd Data-analysis-traning
```

### 2. Create and activate a virtual environment (recommended)

Windows:

```bash
python -m venv .venv
.venv\\Scripts\\activate
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Open the notebooks

```bash
jupyter notebook
```

You can also upload the notebooks to Google Colab and run the cells there.

## Important methodology note

In Task 1, the diabetes dataset's continuous target is converted into a binary label using its median as a threshold. This is a learning exercise for classification practice; it is not a clinically validated diabetes diagnosis model.

## Future improvements

- Add a clear comparison table of model metrics.
- Include visualisations and explain key findings.
- Refactor repeated notebook code into reusable functions.
- Add a reproducible environment and documented Python version.

---

**Author:** Birkaran Singh  
**Focus:** Python • Data Analysis • Machine Learning
