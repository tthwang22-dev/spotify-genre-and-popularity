# Spotify Genre Classification & Popularity Prediction

![Python](https://img.shields.io/badge/Python-202823?style=flat&logo=python&logoColor=1ED760)
![pandas](https://img.shields.io/badge/pandas-202823?style=flat&logo=pandas&logoColor=1ED760)
![scikit-learn](https://img.shields.io/badge/scikit--learn-202823?style=flat&logo=scikitlearn&logoColor=1ED760)
![Matplotlib](https://img.shields.io/badge/Matplotlib-202823?style=flat)

Can audio features distinguish six music genres? How much does knowing a track’s genre improve predictions of its popularity?

**[Open the analysis notebook](spotify_analysis.ipynb)** · [Explore the dataset](#dataset) · [Run locally](#getting-started)

## Key results

| Task | Best test result | Model | Comparison |
| --- | --- | --- | --- |
| Genre classification | **76.6% accuracy** | Random forest | 20.2% accuracy when always predicting the most common genre |
| Popularity prediction | **R² = 0.49** | Linear regression with audio features and genre | R² = 0.12 for the best audio-only model |

The random forest correctly classified **94% of classical tracks** and **57% of country tracks**. Adding genre reduced prediction error for both popularity models. The best model’s mean absolute error was **9.3 popularity points**.

## Audio features by genre and popularity

![Energy versus acousticness across six genres and Pearson correlations between track features and popularity](figures/track-features.png)

Classical and metal mostly separate by energy and acousticness. Instrumentalness had the strongest single-feature correlation with popularity at −0.21.

## Methodology

Both tasks use an 80/20 train–test split and five-fold cross-validation on the training data for model tuning.

- **Genre classification** compares k-nearest neighbors, a linear support vector machine, and a random forest on a stratified split. The first two models scale features within each fold.
- **Popularity prediction** compares linear regression and a decision tree on the same split, first with audio features alone and then with genre labels added. The training-set mean serves as the baseline.

## Dataset

The analysis starts with 114,000 rows from Maharshi Pandya’s [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset).

- **Genre classification** uses 4,029 tracks across six distinct genres. Performance may be lower for more similar genres.
- **Popularity prediction** uses 76,585 entries after deduplication and removal of zero scores. Scores reflect popularity at the time of collection.

## Getting started

Keep [dataset.csv](dataset.csv) in the same directory as the notebook. From the repository root, run the following commands in a Python environment.

```sh
python -m pip install jupyterlab pandas matplotlib scikit-learn
python -m jupyterlab spotify_analysis.ipynb
```

Run the cells in order to reproduce the analysis. The notebook also includes the saved figures and model results.

---

**[Tim Hwang](https://github.com/tthwang22-dev)** · INFO 1998 Final Project
