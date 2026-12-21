# reinforcement

Data-analysis practice notebooks working through the essentials of **NumPy**, **Pandas**, and **Matplotlib/Seaborn** for exploratory data analysis (EDA), using the Titanic dataset for the Pandas and visualization challenges.

## Notebooks

| Notebook | Topic |
|---|---|
| `notebooks/challenge1.ipynb` | **NumPy essentials for EDA** — array shape/dimensions/dtype, indexing and slicing, Boolean masks, and related array operations |
| `notebooks/challenge2.ipynb` | **Pandas** — Series vs. DataFrame, `loc` vs. `iloc`, vectorized operations, `value_counts`, missing values (`isna`/`fillna`/`dropna`), type conversion and `map`/`apply`, filtering with conditions |
| `notebooks/challenge3.ipynb` | **Visualization (Matplotlib & Seaborn)** — age histograms with different bin counts, passengers-per-class bar chart, age-vs-fare scatter plot, and a 2×2 chart grid |

Challenges 2 and 3 load the Titanic CSV from a public URL (`mwaskom/seaborn-data`), so they need an internet connection when run.

## Setup

The project is managed with [uv](https://docs.astral.sh/uv/) and requires Python ≥ 3.14 (see `pyproject.toml` / `.python-version`). Declared dependencies: `numpy`, `pandas`, and `seaborn` (Matplotlib, imported in the notebooks, comes in as a Seaborn dependency).

```bash
uv sync
```

## How to run

Open the notebooks with Jupyter and run the cells in order:

```bash
uv run --with jupyter jupyter notebook notebooks/
```

> Note: `src/reinforcement/__init__.py` is only the default uv project stub (`main()` prints a greeting); the actual work is in the notebooks.
