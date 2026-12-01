# Thesis: SDXL + IP-Adapter Plus, PCA in CLIP feature space

Exploring how CLIP ViT-H penultimate-layer token features (the input to the
IP-Adapter Plus resampler) can be decomposed with PCA and used for steering
and interpolation in SDXL.

## Layout

```
notebooks/
  sdxl_ipa_plus_pca.ipynb   main experiment notebook, PCA decomposition (run in Colab)
  sdxl_ipa_plus_ica.ipynb   same experiments with ICA (PCA reduction + FastICA rotation)
  sdxl_ipa_plus_pca_search.ipynb   new variations by sampling a density model in image-PCA space
figures/                    hand-picked figures for the thesis (optional)
```

Datasets, extracted features (`.npy`) and PCA models stay on Google Drive
under `MyDrive/thesis/` and are git-ignored.

## Running in Colab

Open the notebook directly from GitHub:

https://colab.research.google.com/github/tlonnok/thesis/blob/main/notebooks/sdxl_ipa_plus_pca.ipynb

To save changes made in Colab back to the repo: **File → Save a copy in
GitHub**, pick this repo and the branch, and write a short commit message.

## Workflow

- `main` holds the current working version.
- Each change goes on its own branch (`fix/...`, `exp/...`) and is merged
  through a pull request.
- Milestones are tagged (`v1-baseline`, `v2-...`) so every thesis figure can
  be traced back to the exact code that produced it.
- Notebook outputs are stripped automatically on commit (`nbstripout`, see
  `.gitattributes`). After cloning on a new machine run:

  ```
  pip install nbstripout
  nbstripout --install --attributes .gitattributes
  ```
