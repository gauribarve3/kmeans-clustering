<div align="center">

# 🎨 K-Means Clustering: From Toy Blobs to Titanic Passengers

**Finding groups in data without any labels, choosing the right number of groups, and checking what they mean.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gauribarve3/kmeans-clustering/blob/main/kmeans_clustering.ipynb)

</div>

---

<p align="center"><img src="images/kmeans_vs_true.png" width="85%" alt="True labels vs K-Means clusters"></p>

## ✨ Highlights

- **K-Means on synthetic data**, side by side with the true groups
- **Two ways to choose k:** the elbow method and the silhouette score (both pick **k = 3**)
- **A full scikit-learn pipeline** on real data: imputation → scaling + one-hot encoding → PCA → K-Means
- **Making sense of clusters:** profiling each group and checking survival rates the model never saw

## 🧪 What's inside

| # | Section | What happens |
|:-:|---|---|
| 1 | Synthetic blobs | 200 points, 3 groups, scaled with `StandardScaler` |
| 2 | Fit K-Means | Centroids, SSE (inertia), iterations, labels |
| 3 | Choose k | Elbow curve (k = 1–10) and silhouette score (k = 2–10) |
| 4 | Titanic pipeline | `ColumnTransformer` + `PCA(2)` + `KMeans(3)` with k-means++ |
| 5 | Interpret | Survival rate and profile of each cluster |

<p align="center">
  <img src="images/elbow.png" width="45%" alt="Elbow method">
  <img src="images/silhouette.png" width="45%" alt="Silhouette score">
</p>

## 📈 Results

**Blobs:** K-Means converged in 10 iterations with SSE = 74.58, and both the elbow and the silhouette score point to **k = 3**, the true number of groups.

**Titanic: 891 passengers, clustered without using survival**

| Cluster | Who is in it | Passengers | Avg. fare | Survived |
|:-:|---|:-:|:-:|:-:|
| 0 | Men who boarded at Southampton | 441 | 21.7 | **17%** |
| 1 | All women | 314 | 44.5 | **74%** |
| 2 | Men who boarded at Cherbourg or Queenstown | 136 | 37.9 | **24%** |

<p align="center"><img src="images/titanic_clusters_pca.png" width="55%" alt="Titanic clusters in PCA space"></p>

> 💡 The clusters were built only from class, age, family, fare, sex and port, yet they separate survivors strongly: 74% of the women's cluster survived vs 17% of the Southampton men. Survival was never shown to the model. The plot also shows a limit: after one-hot encoding, sex and port dominate the distances, so the clusters follow those two columns.

## 🧠 Key ideas

- **K-Means loop:** place k centroids → assign each point to the nearest → move centroids to the mean → repeat
- **SSE / inertia:** total squared distance to the nearest centroid (lower is tighter)
- **Silhouette score:** −1 to 1, how well each point fits its own cluster vs the next one
- **Why scale first:** K-Means uses distances, so a feature in rupees would drown one in years

## 🚀 Run it

```bash
git clone https://github.com/gauribarve3/kmeans-clustering.git
cd kmeans-clustering
pip install -r requirements.txt
jupyter notebook kmeans_clustering.ipynb
```

No downloads needed: the blobs are generated and Titanic loads from Seaborn.

## 🛠️ Tech stack

`Python` · `scikit-learn` (`KMeans`, `PCA`, `Pipeline`, `ColumnTransformer`, `SimpleImputer`, `OneHotEncoder`) · `pandas` · `Seaborn` · `Matplotlib`

## 📚 What I learned

- Picking k with evidence instead of guessing
- Building one pipeline that handles missing values, mixed column types and dimensionality reduction
- Clusters only become useful once you **interpret** them

---

<sub>Part of my Machine Learning lab work.</sub>
