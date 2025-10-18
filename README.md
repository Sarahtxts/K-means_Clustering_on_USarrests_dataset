# K-Means Clustering on USArrests Dataset

## 📖 Overview

This project demonstrates the application of **K-Means Clustering** for unsupervised learning on the classic USArrests dataset.  
Using Python and Jupyter Notebook, the notebook walks through data scaling, cluster determination, evaluation of cluster quality, and visualization of groupings.

***

## 🎯 Objectives

- Explore and preprocess the USArrests dataset.
- Apply K-Means clustering to segment US states based on arrest statistics.
- Evaluate cluster quality using inertia and silhouette scores.
- Interpret and visualize the clustering results.

***

## ⚙️ Technologies Used

| Category         | Libraries/Tools         |
|------------------|------------------------|
| Language         | Python (Jupyter)       |
| Data Handling    | pandas, numpy          |
| Clustering       | scikit-learn           |
| Visualization    | matplotlib, seaborn    |

***

## 📊 Methodology

1. **Data Import & Preparation**
    - Loaded the USArrests dataset containing crime data for US states.
    - Explored variables: Murder, Assault, UrbanPop, Rape.
    - Scaled features using `StandardScaler` for optimal clustering.

2. **EDA & Visualization**
    - Examined feature distributions and pairwise relationships.
    - Used heatmaps and pairplots to understand the data structure.

3. **K-Means Clustering**
    - Determined the optimal number of clusters (`n_clusters`) using the elbow method (inertia) and silhouette score.
    - Applied `KMeans` with the chosen cluster count.
    - Assigned cluster labels to each state.

4. **Cluster Analysis**
    - Interpreted centroids of each cluster and compared average feature values by group.
    - Visualized state segmentation and assessed cluster validity.

***

## 💡 Key Insights

- **Feature scaling** significantly improves clustering quality.
- States cluster naturally based on violent and non-violent crime rates.
- Silhouette scores and inertia plots help guide the choice of the number of clusters.

***

## 🚀 How to Run

1. **Clone or download** this repository.
2. **Install dependencies:**  
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
3. **Open the notebook:**  
   ```bash
   jupyter notebook KMeans_arrests.ipynb
   ```
4. **Run all cells** sequentially to process data, perform clustering, and view the outputs.

***

## 📈 Sample Results

- **Cluster centroids:** Mean values of features for each group (Murder, Assault, UrbanPop, Rape)
- **Evaluation metrics:**  
  - *Inertia (within-cluster sum-of-squares)*
  - *Silhouette score (cluster separation quality)*

*(Exact numbers depend on random state and dataset version.)*

***

## 👩‍💻 Author

Sarah S V  
B.Tech – Artificial Intelligence & Data Science  
Rajalakshmi Institute of Technology, Chennai  
📧 [sarahsv.codes@gmail.com](mailto:sarahsv.codes@gmail.com)  
🔗 [LinkedIn Profile](https://www.linkedin.com/in/sarahsv3107/)

***

## 📚 References

- [scikit-learn: KMeans Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)
- [USArrests Dataset Info](https://vincentarelbundock.github.io/Rdatasets/datasets.html)
- [Matplotlib Documentation](https://matplotlib.org/)
- [Seaborn Documentation](https://seaborn.pydata.org/)

***
