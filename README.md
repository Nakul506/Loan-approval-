# Loan Approval Analysis (EDA)

A clean, reproducible exploratory data analysis (EDA) of a loan approval dataset, built around the Jupyter notebook **`Loan_Approval_Analysis.ipynb`**.

> **What this repo contains**
> - A single, self‑contained notebook for data cleaning, exploration and visualization.
> - Lightweight Python dependencies (no heavy ML frameworks required).

## 📁 Project structure

```
.
├── Loan_Approval_Analysis.ipynb   # Main analysis notebook
├── data/
│   └── loan_sanction_test (1).csv      # Place the dataset here (rename if needed)
└── README.md
```

> If your dataset has a different name/path, update the file path in the notebook's first data‑loading cell.

## 📊 Dataset

The notebook expects a CSV with loan application records (e.g., demographics, income, loan amount/term, credit history). In the original notebook we found a reference to a file named **`loan_sanction_test (1).csv`** (likely downloaded from Kaggle or a coursework link). If your file has a different name, place it in `data/` and update the path in the notebook.

Common columns you might see:
- Applicant/Coapplicant income, Loan amount, Loan term
- Credit history flags
- Property area / Education / Gender / Marital status
- (Optional) Target such as `Loan_Status`

## 🛠️ Environment setup

You can use **conda** or **pip**. Below is a minimal environment that matches the notebook imports.

```bash
# Option A — conda
conda create -n loan-eda python=3.11 -y
conda activate loan-eda
pip install pandas numpy matplotlib seaborn plotly jupyter
```

```bash
# Option B — pip / venv
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install pandas numpy matplotlib seaborn plotly jupyter
```

> If you prefer, generate a `requirements.txt` with the exact versions you use and install via `pip install -r requirements.txt`.

## ▶️ How to run

1. Create the folder and place the dataset:
   ```bash
   mkdir -p data
   mv /path/to/your-dataset.csv data/loan_sanction_test (1).csv
   ```
2. Start Jupyter:
   ```bash
   jupyter notebook
   ```
3. Open **`Loan_Approval_Analysis.ipynb`** and run cells from top to bottom.

## 📈 What the notebook does

- Loads and inspects the dataset shape, data types, and basic statistics
- Handles missing values and performs basic cleaning (as needed)
- Creates visualizations (matplotlib/Seaborn/Plotly) to explore distributions and relationships
- Summarizes key insights for loan approval tendencies

> Note: This notebook is focused on EDA. If you later add modeling (e.g., Logistic Regression, Random Forest), consider a separate section or a second notebook.

## 🧪 Reproducibility tips

- Set a random seed for any sampling steps: `np.random.seed(42)`
- Keep raw data immutable; save cleaned versions as `data/processed_*.csv`
- Use consistent units and clear naming for engineered features

## 🧩 Customization

- **Different file name?** Update the CSV path in the first cell.
- **Different columns?** Adjust the visualization code to match your column names.
- **Interactive plots?** The notebook supports Plotly for interactive charts.

## ✅ Checklist before pushing to GitHub

- [ ] Remove any absolute paths (use relative paths like `data/…`)
- [ ] Clear/refresh outputs if desired (or keep key figures rendered)
- [ ] Add a short “Results” markdown cell summarizing your findings
- [ ] (Optional) Add a `requirements.txt` and `.gitignore`

## 📜 License

This project is released under the MIT License. Feel free to modify and use it for learning or analysis.

---

**Maintainer note:** If someone else is using this repo, they only need to put the dataset CSV in `data/`, install the dependencies listed above, and run the notebook. That's it!

