# CLAUDE.md

Instructions for building ML/AI projects in this repository.

## Repository layout

Each project lives in its own subfolder under `challengers/`, following this structure:

```
project_name/
├── data/            # Datasets (gitignored if large; document the download link in README)
├── notebooks/       # Jupyter notebooks for EDA and result demonstration
├── src/             # Reusable Python modules (preprocessing, training, evaluation)
├── models/          # Serialized trained models (gitignored)
├── reports/         # Figures, metrics tables, technical write-ups
├── tests/           # pytest tests
└── README.md        # Execution instructions
```

Notebooks are for narrative and demonstration; any logic used more than once belongs in `src/` and gets imported by the notebook.

## Environment and tooling

- Python 3.11+, one virtual environment per project (venv or Poetry).
- Pin dependencies in `requirements.txt` or `pyproject.toml` at the project level.
- Set random seeds (`random`, `numpy`, framework-specific) everywhere and expose them as constants — every run must be reproducible.
- Core stack: pandas, numpy, scikit-learn, matplotlib/seaborn, SHAP for explainability.
- Deep learning: PyTorch preferred; TensorFlow/Keras acceptable.
- Optimization/metaheuristics: DEAP for genetic algorithms, or hand-rolled implementations when the design needs to be explicit.
- LLM integrations: use official SDKs; load API keys from environment variables (`.env` is gitignored) — never hardcode credentials.
- Docker is optional; when used, keep the Dockerfile at the project root.

## ML workflow standards

Every modeling task follows this sequence:

1. **EDA** — descriptive statistics, distribution plots, correlation analysis, and a *written discussion* of findings (not just plots).
2. **Preprocessing** — build an explicit sklearn `Pipeline`/`ColumnTransformer`: missing-value handling, encoding of categoricals, scaling of numerics. No one-off manual transformations scattered through notebooks.
3. **Split before fitting** — clear train/test separation (stratified for imbalanced targets). All fitting, including scalers and encoders, happens inside the pipeline on training data only. No data leakage.
4. **Modeling** — compare at least two different algorithms and document why they were chosen.
5. **Evaluation** — report accuracy, precision, recall, and F1 at minimum, plus a confusion matrix for classification. Justify the metric choice for the problem (e.g., prioritize recall when false negatives are costlier).
6. **Explainability** — feature importance and SHAP analysis, with interpretation written for the intended audience.
7. **Critical discussion** — address real-world applicability and limitations of the model.

## Notebooks

- All notebook content — markdown cells, comments, section titles, and plot labels — is written in **Portuguese (pt-BR)**.
- One notebook per purpose (e.g., `01_eda.ipynb`, `02_modeling.ipynb`), numbered in execution order.
- Structure each notebook with clear markdown section headers (e.g., `## 1. Carregamento dos dados`, `## 2. Análise exploratória`) so it reads as a report.
- Every step must be explained: a markdown cell (or descriptive comment) before each code block describing what the step does and why, and a discussion of the results after it.
- Notebooks must run top-to-bottom cleanly after a fresh kernel restart.
- Save every figure and metrics table programmatically to `reports/` — never rely on screenshots of cells.
- Plots must have titles, axis labels, and legends (in pt-BR).

## README documentation

Every project `README.md` is written in **Portuguese (pt-BR)** and must contain:

- **Descrição** — what the project does and the problem it solves.
- **Arquitetura** — overview of the solution: folder structure, main modules, and how components interact (a diagram is welcome).
- **Requisitos** — Python version, dependencies, and any external services or credentials (e.g., API keys via `.env`).
- **Instalação** — step-by-step setup: creating the virtual environment and installing dependencies.
- **Como executar** — exact commands to run the project end-to-end, including how to obtain the dataset and the order in which to run notebooks/scripts.
- **Resultados** — summary of key results with pointers to `reports/`.

## Code style

- Type hints on public functions in `src/`; docstrings explaining the *why* behind non-obvious modeling decisions.
- Small, testable functions — write pytest tests for preprocessing steps, custom metrics, and any algorithmic components (e.g., GA operators, fitness functions).
- Keep LLM prompts in version-controlled template files (e.g., `src/prompts/`), not inline strings.

## Project checklist

Before considering a project done, verify:

- [ ] `README.md` in pt-BR with all required sections (descrição, arquitetura, requisitos, instalação, como executar, resultados)
- [ ] Dataset included or download link documented
- [ ] Reproducible runs (fixed seeds, pinned dependencies)
- [ ] Notebooks in pt-BR, with explanatory sections, running cleanly top-to-bottom
- [ ] Results artifacts (plots, metrics) committed under `reports/`
- [ ] Tests passing
