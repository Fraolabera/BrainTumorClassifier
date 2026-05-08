## Setup

This notebook downloads the dataset directly from Kaggle, so you'll need a Kaggle API token to run it.

1. Go to [kaggle.com](https://www.kaggle.com) → Settings → API → **Create New Token**
2. Copy the token value
3. Open the notebook and find the line in **Cell 1**:
```python
   os.environ["KAGGLE_API_TOKEN"] = "YOUR_KAGGLE_API_TOKEN_HERE"
```
4. Replace `YOUR_KAGGLE_API_TOKEN_HERE` with your token, then run the notebook top to bottom.

> ⚠️ Don't commit your token to GitHub. If you plan to share the notebook, remove the token first or load it from Colab Secrets / an environment variable instead.
