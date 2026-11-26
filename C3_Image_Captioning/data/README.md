# C3 data

The dataset is **not** committed (≈ 1 GB). Download Flickr8k and place it so that the folder looks like:

```
C3_Image_Captioning/data/
├── captions.txt      # image,caption (40,455 rows)
└── Images/           # 8,091 .jpg files
```

Option 1 — kagglehub (no API token needed for this public dataset):

```python
import kagglehub
p = kagglehub.dataset_download("adityajn105/flickr8k")   # then copy captions.txt and Images/ here
```

Option 2 — on Kaggle Notebooks (used for the reported run): *File → Import Notebook* (upload `C3_notebook.ipynb`),
*Add Input → adityajn105/flickr8k*, *Settings → Accelerator → GPU*, *Settings → Internet → On*, then *Run All*.
The notebook finds the attached dataset under `/kaggle/input` automatically.

Source: M. Hodosh, P. Young, J. Hockenmaier, "Framing image description as a ranking task: data, models and
evaluation metrics," *JAIR*, vol. 47, pp. 853–899, 2013. Kaggle mirror:
https://www.kaggle.com/datasets/adityajn105/flickr8k

The notebook caches CNN features and checkpoints in `C3_Image_Captioning/cache/` (git-ignored).
