# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single Python data-science project: one Jupyter notebook
(`Analyzing Home Sales in King's County (1).ipynb`) that runs regression models
(simple/multiple linear, polynomial pipeline, Ridge) on the King County house
sales dataset. There is no server/backend/frontend and no build step.

### Environment
- Uses **Python 3.11** (installed via the deadsnakes apt PPA) in a virtualenv at
  `.venv/`. Python 3.12 is the system default but is NOT used here: the notebook
  relies on **pandas 1.x** semantics (`df.corr()` silently dropping non-numeric
  columns, `df.drop(axis=..., columns=...)`, `Series.replace(..., inplace=True)`),
  which break on pandas 2.x/3.x. Pinned versions live in `requirements.txt` and
  require Python 3.11.
- The update script recreates/refreshes `.venv` and installs `requirements.txt`,
  so dependencies are ready at session start. Always run commands via the venv,
  e.g. `.venv/bin/jupyter`, `.venv/bin/python`.

### Data
- The notebook fetches its dataset at runtime over HTTPS from IBM Cloud Object
  Storage (`kc_house_data_NaN.csv`). Outbound internet access is required to run
  it; there is no local copy.

### Run / test
- Run the notebook headless (end-to-end "test"):
  `.venv/bin/jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=600 "Analyzing Home Sales in King's County (1).ipynb" --output /tmp/executed.ipynb`
  A clean run finishes with 0 cell errors and produces R² values (~0.49 simple,
  ~0.66 multiple, ~0.75 polynomial, ~0.65/0.70 Ridge).
- Interactive dev server: `.venv/bin/jupyter lab --no-browser --ip=127.0.0.1 --port=8888`.
- There is no configured linter/build; a lightweight syntax check is
  `jupyter nbconvert --to script` piped into `python -m py_compile`.
