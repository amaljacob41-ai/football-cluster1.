# Football Player Position Clustering & Profiling Analysis

## Project Overview
This project demonstrates how unsupervised machine learning techniques can be applied to classify and profile professional football (soccer) players based entirely on their physical and performance statistics. By analyzing features such as goals, assists, passing accuracy, tackles, speed, and salary, we aim to discover natural groupings among players and see if they correspond to conventional on-field positions.

## Objectives
- **Synthetic Dataset Generation:** Generate a realistic, controlled synthetic dataset of $1,000$ football players categorized into 5 true playing groups: *Attackers*, *Creative Midfielders*, *Defensive Midfielders*, *Defenders*, and *Goalkeepers*.
- **Data Preprocessing:** Standardize the numerical performance attributes using `StandardScaler` to ensure uniform scale contribution during clustering.
- **Hierarchical Clustering (Agglomerative):** Construct a Dendrogram using Ward's linkage method to visually assess the hierarchical distance and optimal cluster split.
- **Partitioning Clustering (K-Means):** Run the K-Means algorithm to partition the players into 5 distinct groups.
- **Model Comparison & Validation:** Compare the clustering results of both Hierarchical and K-Means algorithms using the **Silhouette Score** and cross-tabulation metrics to evaluate the consistency of the identified player profiles.
