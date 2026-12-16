# DSE AI Stock Agent

## Export data from your completed Colab notebook
Run this after Step 69. This exports up to 252 observations per security with the exact trained features, rather than the entire large dataset.

```python
from google.colab import files
cols = list(dict.fromkeys(['Trading_Code','Date'] + list(features) + [c for c in ['Financial_Year','Cash_Dividend_Per_Share','Assumed_Available_Date'] if c in df.columns]))
export = df.sort_values(['Trading_Code','Date']).groupby('Trading_Code').tail(252)
export[cols].to_csv('latest_features.csv', index=False)
files.download('latest_features.csv')
import sklearn, lightgbm, numpy, pandas
print(sklearn.__version__, lightgbm.__version__, numpy.__version__, pandas.__version__)
```
Place latest_features.csv in data/ or upload it via the app sidebar. Do not substitute the original OHLCV CSV: it lacks trained features. Match requirements.txt versions to the Colab versions printed above if model loading fails. Only load trusted pickle files.

## Run locally
`pip install -r requirements.txt`

`streamlit run app.py`

## Deploy
Create a new GitHub repository, upload the contents of this folder (not the ZIP), and select app.py as the entrypoint on https://share.streamlit.io/. If the CSV exceeds GitHub's file limit, upload it through the app sidebar instead. For persistent deployment, export fewer history rows if necessary.

The supplied archive has only horizon models, not standalone LightGBM/XGBoost models. The app uses the available horizons. Financial dates are provisional; reported dividend percentage is not verified cash paid. No live feed or external AI chat is included. The original repository was inaccessible, so this is a standalone implementation rather than an exact clone.
