# Spotify Genre and Popularity

**INFO 1998 Final Project** · Tim Hwang

Can track features classify six genres? Does adding genre improve popularity predictions?

[Open the analysis notebook](Spotify_Final_Project.ipynb) · [View the original dataset on Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset)

## Results

| Task | Best model | Test performance |
| --- | --- | --- |
| Classify six genres | Random forest | **76.6% accuracy** compared with 20.2% for the baseline |
| Predict popularity | Linear regression with audio features and genre | **R² = 0.49** with a mean absolute error of 9.3 points |

The random forest correctly labeled 94% of classical tracks and 57% of country tracks. For popularity, the best model using audio features alone reached an R² of 0.12. Adding genre lowered test error for both regression models.

## Explore the track features

![Energy versus acousticness across six genres and Pearson correlations between track features and popularity](figures/track-features.png)

Classical and metal mostly separate by energy and acousticness. Instrumentalness had the strongest single-feature correlation with popularity at −0.21.

## Data and scope

The analysis starts with 114,000 rows from Maharshi Pandya’s [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset).

- **Genre classification** uses 4,029 tracks across six distinct genres. Performance may be lower for more similar genres.
- **Popularity prediction** uses 76,585 entries after deduplication and removal of zero scores. Scores reflect popularity at the time of collection.

## Run the notebook

Keep [dataset.csv](dataset.csv) in the same directory as the notebook. From the repository root, run the following commands in a Python environment.

```sh
python -m pip install jupyterlab pandas matplotlib scikit-learn
python -m jupyterlab Spotify_Final_Project.ipynb
```

Run the cells in order to reproduce the analysis. The notebook also includes the saved figures and model results.
