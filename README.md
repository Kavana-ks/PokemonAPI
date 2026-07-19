# Pokemon Primary-Type Classifier

Predicts a Pokemon's primary type (fire, water, grass, etc.) from its base
stats, using data pulled live from [PokeAPI](https://pokeapi.co) (no API key
required).

## Project structure

```
pokemon-classifier/
├── data/
│   ├── raw_data.csv         (created by fetch_data.py)
│   └── clean_data.csv       (created by eda_and_clean.py)
├── fetch_data.py
├── eda_and_clean.py
├── train_model.py
├── app.py
├── model.pkl                (created by train_model.py)
├── scaler.pkl                (created by train_model.py)
├── label_encoder.pkl         (created by train_model.py)
├── model_metrics.json        (created by train_model.py)
├── requirements.txt
└── README.md
```

## Setup (run these once)

1. **Install Python 3.9+** if you don't have it already.
2. **Open this folder in VS Code**: `File > Open Folder...`
3. **Create a virtual environment** (recommended so packages don't clash
   with anything else on your machine). Open a terminal in VS Code
   (`` Ctrl+` `` / `` Cmd+` ``) and run:

   ```bash
   python -m venv venv
   ```

   Activate it:
   - Mac/Linux: `source venv/bin/activate`
   - Windows (PowerShell): `venv\Scripts\Activate.ps1`

   You should see `(venv)` appear at the start of your terminal prompt.
   In VS Code, also select this interpreter: `Ctrl+Shift+P` →
   "Python: Select Interpreter" → pick the one inside `venv`.

4. **Install dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

## Running the pipeline (run in this order)

```bash
# 1. Pull ~300 Pokemon from PokeAPI and save data/raw_data.csv
python fetch_data.py

# 2. Explore, plot, and clean the data -> data/clean_data.csv (+ PNG plots in data/)
python eda_and_clean.py

# 3. Train + compare models, save model.pkl / scaler.pkl / label_encoder.pkl / model_metrics.json
python train_model.py

# 4. Launch the dashboard
streamlit run app.py
```

Step 4 will open a browser tab at `http://localhost:8501`. Click through
all 5 sections (sidebar: Overview, Data, EDA, Model Performance, Live
Prediction) and confirm everything works before deploying.

## Deploying for free (Streamlit Community Cloud)

1. Push this whole folder to a GitHub repo (including the `data/*.csv`
   files and the `.pkl`/`.json` artifacts — don't `.gitignore` them):

   ```bash
   git init
   git add .
   git commit -m "Initial dashboard"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

2. Go to https://share.streamlit.io and sign in with GitHub.
3. Click **New app**, pick your repo/branch, set **Main file path** to
   `app.py`, then **Deploy**.
4. Your dashboard will be live at `https://<your-app-name>.streamlit.app`.

Any future `git push` to `main` auto-redeploys the app.

## Notes on data cleaning decisions

See the printed output of `eda_and_clean.py` (or add a `NOTES.md`) for the
reasoning behind each cleaning step: median-imputing missing stats, dropping
duplicates, keeping stat outliers (they're legendary Pokemon, not errors),
merging rare types into "other", and turning `secondary_type` into a
boolean `has_secondary_type` feature instead of imputing a fake type.
