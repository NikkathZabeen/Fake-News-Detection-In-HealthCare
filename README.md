# Covid-19 Fake News Detection

This project builds a text-classification pipeline to detect **fake vs real COVID-19 news tweets** using classical machine learning.

The implementation is provided as a Google Colab/Jupyter notebook: `covid19.ipynb`.

## Project Overview

The notebook includes:
- Data loading from Excel files
- Text preprocessing (lowercasing, number/punctuation removal, trimming)
- TF-IDF feature extraction
- Model training and evaluation
- Basic visualization using word clouds

## Repository Contents

- `covid19.ipynb` — end-to-end experiment notebook
- `README.md` — project documentation

## Dataset

The notebook expects these files:
- `Constraint_English_Train.xlsx`
- `Constraint_English_Val.xlsx`
- `english_test_with_labels.xlsx`

In the current notebook, files are loaded from Google Drive paths under:

`/content/drive/MyDrive/CovidDataset/CovidDataset/`

Update these paths if your files are stored elsewhere.

## Dependencies

Install the required Python packages before running:

- pandas
- numpy
- matplotlib
- scikit-learn
- openpyxl
- wordcloud

Example:

```bash
pip install pandas numpy matplotlib scikit-learn openpyxl wordcloud
```

## How to Run

1. Open `covid19.ipynb` in Google Colab (recommended) or Jupyter.
2. Mount Google Drive if using Colab.
3. Ensure dataset file paths are correct.
4. Run cells in order to preprocess data, train models, and evaluate results.

## Notes

- The notebook is experiment-focused and can be modularized later into reusable scripts.
- For reproducibility, consider pinning package versions in a `requirements.txt`.
