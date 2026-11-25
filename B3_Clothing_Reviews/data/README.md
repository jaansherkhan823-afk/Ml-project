# B3 data

The dataset is **not** committed. Download it and place the CSV here as
`data/Womens Clothing E-Commerce Reviews.csv`.

Option 1 — kagglehub (no API token needed for this public dataset):

```python
import kagglehub, shutil, glob, os
p = kagglehub.dataset_download("nicapotato/womens-ecommerce-clothing-reviews")
for f in glob.glob(os.path.join(p, "*.csv")):
    shutil.copy(f, "B3_Clothing_Reviews/data/")
```

Option 2 — Kaggle CLI: `kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p B3_Clothing_Reviews/data/`

Source: N. Brooks, *Women's E-Commerce Clothing Reviews*, Kaggle, 2018.
https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews — licence CC0 (public domain).
23,486 rows × 10 feature columns (plus an unnamed index column).
