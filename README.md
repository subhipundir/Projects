#  Cardiovascular Disease Prediction

An end-to-end machine learning pipeline that predicts the presence of cardiovascular disease from patient health records, built as part of the *Corizo AI Internship*.

Five classification models are trained, evaluated and compared on the Kaggle Cardiovascular Disease dataset.

---

##  Project Overview

| Item | Details |
|------|---------|
| *Problem type* | Binary classification (cardio: 0 = no disease, 1 = disease) |
| *Dataset* | cardio_train.csv (Kaggle Cardiovascular Disease dataset) |
| *Raw size* | 70,000 rows × 13 columns |
| *After cleaning* | 62,674 rows |
| *Train / Test split* | 80 / 20 stratified (50,139 train / 12,535 test) |
| *Environment* | Jupyter Notebook (Python) |

---

##  Models Used

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Decision Tree
5. Random Forest

---

##  Results

| Model | Accuracy |
|-------|----------|
| *SVM*  | *72.99%* |
| Random Forest | 72.76% |
| Decision Tree | 72.09% |
| Logistic Regression | 72.01% |
| KNN | 71.38% |

*Best model:* SVM, with Random Forest a very close second.

> Note: SVM is computationally heavy on a dataset of this size, so training takes noticeably longer than the other models.

---

##  Workflow


Data Loading → Data Cleaning → EDA → Preprocessing / Scaling
      → Stratified Train-Test Split → Model Training
      → Evaluation & Comparison → Prediction


---

##  Repository Structure


├── cardio_train.csv
├── Cardiovascular_Disease_Prediction.ipynb
├── README.md
└── requirements.txt


---

##  Installation & Usage

bash
# 1. Clone the repository
git clone https://github.com/<subhipundir>/<Projects>.git
cd <Projects>

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Jupyter and run the notebook
jupyter notebook


### requirements.txt


numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter


---

##  Dataset Features

| Feature | Description |
|---------|-------------|
| age | Age of the patient |
| gender | Gender |
| height | Height (cm) |
| weight | Weight (kg) |
| ap_hi | Systolic blood pressure |
| ap_lo | Diastolic blood pressure |
| cholesterol | Cholesterol level |
| gluc | Glucose level |
| smoke | Smoking status |
| alco | Alcohol intake |
| active | Physical activity |
| cardio | *Target*: presence of cardiovascular disease |

---

##  Tech Stack

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

---

##  Future Improvements

- Hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
- Try boosting models (XGBoost, LightGBM)
- Feature engineering (e.g., BMI, pulse pressure)
- Deploy as a web app (Streamlit / Flask)

---

##  Author

*Subhi Pundir*
B.Tech (AI & ML), Amity University
Corizo AI Internship

---

##  License

This project is for educational purposes. Dataset credit: Kaggle Cardiovascular Disease dataset.





# PROJECT 2: Spotify Songs' Genre Segmentation

Unsupervised learning project that clusters Spotify tracks using their audio features, compares the clusters with the actual playlist genres, and builds a cluster-based song recommendation system with an embedded Spotify player.

Developed as Project 2 of the Corizo AI internship.

## Dataset

- File: `spotify dataset.csv`
- Raw size: 32,833 tracks, 23 columns
- After cleaning: 28,352 tracks
- Playlist genres (6): edm, rap, pop, r&b, latin, rock
- Subgenres: 24, playlist names: 449

Audio features used for clustering (12): danceability, energy, key, loudness, mode, speechiness, acousticness, instrumentalness, liveness, valence, tempo, duration_ms.

## Workflow

1. Pre-processing: dropped rows with missing track name, artist or album name; removed duplicate `track_id`; standardized the 12 audio features with `StandardScaler`
2. EDA: genre distribution, feature histograms, boxplots for outliers, genre-wise mean feature heatmap, danceability vs energy scatter, popularity by genre, pairplot
3. Correlation matrix of audio features and track popularity
4. Optimal k: elbow method and silhouette score for k = 2 to 10
5. Clustering: K-Means with k = 6 (matching the 6 playlist genres)
6. Visualization: 2D PCA projection, coloured by cluster and by actual genre
7. Cluster analysis: cluster vs playlist genre heatmap, cluster distribution inside the top 10 playlists
8. Recommendation system: finds the song's cluster, then returns the nearest neighbours (Euclidean distance, `NearestNeighbors`) from the same cluster
9. Playback: embeds the Spotify player for any track using its `track_id`

## Tech Stack

Python 3, pandas, NumPy, matplotlib, seaborn, scikit-learn, Jupyter Notebook

## Project Structure

    spotify-genre-segmentation/
    |-- spotify dataset.csv
    |-- PROJECT2.ipynb
    |-- requirements.txt
    |-- README.md

## Installation

    git clone <https://github.com/subhipundir/Projects>
    cd spotify-genre-segmentation
    pip install -r requirements.txt

## Usage

    jupyter notebook PROJECT2.ipynb

Run all cells in order, then:

    # Get 5 similar songs
    recommend_songs("Memories - Dillon Francis Remix")

    # Clean printed output
    display_recommendation("Memories - Dillon Francis Remix")

    # Recommend and play the top result (Spotify embed player)
    recommend_and_play("Memories - Dillon Francis Remix")

    # Play any song directly
    play_song("Senorita")

If a song is not in the dataset, the function returns a "not found" message.

## Results

- K-Means was run with k = 6. Silhouette scores are low (about 0.10 for k = 3 to 6, 0.149 for k = 2), which shows that audio features of different genres overlap heavily
- The first two PCA components explain about 31% of the variance (18.1% and 12.9%)
- Some genres form clearer groups (for example edm in cluster 4, rock in cluster 0), while pop, latin and r&b mix across clusters
- Sample recommendation test: for one pop song, 3 of 5 recommendations were pop (60% genre match)

## Limitations

- Clustering uses audio features only, so clusters do not map one-to-one to playlist genres
- The same song can appear multiple times in recommendations (different playlists or versions share the same name)
- Recommendation accuracy was checked on a few sample songs, not the whole dataset

## Future Improvements

- Remove duplicate track names from recommendations
- Evaluate the recommender on many songs, not just samples
- Try DBSCAN, Gaussian Mixture Models or hierarchical clustering
- Add lyrics or artist metadata to the features
- Deploy as a Streamlit app

## Author

Subhi Pundir
B.Tech AIML

## License

This project is for educational purposes.
# Spotify Songs' Genre Segmentation

Unsupervised learning project that clusters Spotify tracks using their audio features, compares the clusters with the actual playlist genres, and builds a cluster-based song recommendation system with an embedded Spotify player.

Developed as Project 2 of the Corizo AI internship.

## Dataset

- File: `spotify dataset.csv`
- Raw size: 32,833 tracks, 23 columns
- After cleaning: 28,352 tracks
- Playlist genres (6): edm, rap, pop, r&b, latin, rock
- Subgenres: 24, playlist names: 449

Audio features used for clustering (12): danceability, energy, key, loudness, mode, speechiness, acousticness, instrumentalness, liveness, valence, tempo, duration_ms.

## Workflow

1. Pre-processing: dropped rows with missing track name, artist or album name; removed duplicate `track_id`; standardized the 12 audio features with `StandardScaler`
2. EDA: genre distribution, feature histograms, boxplots for outliers, genre-wise mean feature heatmap, danceability vs energy scatter, popularity by genre, pairplot
3. Correlation matrix of audio features and track popularity
4. Optimal k: elbow method and silhouette score for k = 2 to 10
5. Clustering: K-Means with k = 6 (matching the 6 playlist genres)
6. Visualization: 2D PCA projection, coloured by cluster and by actual genre
7. Cluster analysis: cluster vs playlist genre heatmap, cluster distribution inside the top 10 playlists
8. Recommendation system: finds the song's cluster, then returns the nearest neighbours (Euclidean distance, `NearestNeighbors`) from the same cluster
9. Playback: embeds the Spotify player for any track using its `track_id`

## Tech Stack

Python 3, pandas, NumPy, matplotlib, seaborn, scikit-learn, Jupyter Notebook

## Project Structure

    spotify-genre-segmentation/
    |-- spotify dataset.csv
    |-- PROJECT2.ipynb
    |-- requirements.txt
    |-- README.md

## Installation

    git clone <https://github.com/subhipundir/Projects>
    cd spotify-genre-segmentation
    pip install -r requirements.txt

## Usage

    jupyter notebook PROJECT2.ipynb

Run all cells in order, then:

    # Get 5 similar songs
    recommend_songs("Memories - Dillon Francis Remix")

    # Clean printed output
    display_recommendation("Memories - Dillon Francis Remix")

    # Recommend and play the top result (Spotify embed player)
    recommend_and_play("Memories - Dillon Francis Remix")

    # Play any song directly
    play_song("Senorita")

If a song is not in the dataset, the function returns a "not found" message.

## Results

- K-Means was run with k = 6. Silhouette scores are low (about 0.10 for k = 3 to 6, 0.149 for k = 2), which shows that audio features of different genres overlap heavily
- The first two PCA components explain about 31% of the variance (18.1% and 12.9%)
- Some genres form clearer groups (for example edm in cluster 4, rock in cluster 0), while pop, latin and r&b mix across clusters
- Sample recommendation test: for one pop song, 3 of 5 recommendations were pop (60% genre match)

## Limitations

- Clustering uses audio features only, so clusters do not map one-to-one to playlist genres
- The same song can appear multiple times in recommendations (different playlists or versions share the same name)
- Recommendation accuracy was checked on a few sample songs, not the whole dataset

## Future Improvements

- Remove duplicate track names from recommendations
- Evaluate the recommender on many songs, not just samples
- Try DBSCAN, Gaussian Mixture Models or hierarchical clustering
- Add lyrics or artist metadata to the features
- Deploy as a Streamlit app

## Author

Subhi Pundir
B.Tech AIML

## License

This project is for educational purposes.


