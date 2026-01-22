Dimensionality Reduction & Clustering from Scratch (Breast Cancer Dataset)

Implementation and comparison of PCA, Autoencoder, K-Means, and Gaussian Mixture Models (GMM) from scratch on the Breast Cancer dataset.
The goal is to study how different dimensionality reduction techniques affect clustering quality and class separability.

Dataset size: 569 samples × 30 features (standardized).

------------------------------------------------------------

Example Output

PCA 2D projection, autoencoder loss curve, K-Means inertia, and GMM model selection plots.
(Plots can be exported from the notebook and placed here.)

------------------------------------------------------------

Methods Implemented

1. PCA (from scratch)

- Covariance matrix eigen-decomposition.
- Explained variance ratio and cumulative variance.
- Projection and inverse reconstruction.
- Reconstruction error computation.
- Number of components tested from 2 to 20.

Observations:
- Best clustering performance occurs at 2D PCA.
- First few components explain most of the variance.
- Increasing dimensionality reduces clustering quality.

------------------------------------------------------------

2. Autoencoder (from scratch)

- Fully connected symmetric architecture.
- ReLU activation.
- Bottleneck size varied from 2 to 20.
- Mini-batch gradient descent.
- L2 regularization and learning-rate decay.
- Training loss tracking.

Observations:
- 2D latent space gives the strongest class separation.
- Latent representations outperform PCA.
- Loss decreases steadily and converges.

------------------------------------------------------------

3. K-Means (from scratch)

- K-Means++ initialization.
- Euclidean distance.
- Iterative centroid updates.
- Inertia (WCSS) tracking.

Applied on:
- Original data.
- PCA-reduced data.
- Autoencoder latent space.

Observations:
- Dimensionality reduction improves clustering performance.
- Hard clustering aligns reasonably with ground truth labels.

------------------------------------------------------------

4. Gaussian Mixture Models (from scratch)

- Expectation-Maximization (EM) algorithm.
- Covariance types: full, tied, diagonal, spherical.
- Log-likelihood tracking.
- AIC and BIC for model selection.
- Soft cluster assignments.

Observations:
- GMM models cluster shape better than K-Means.
- Best results achieved after PCA or Autoencoder reduction.
- More flexible than centroid-based clustering.

------------------------------------------------------------

Evaluation Metrics

- Silhouette Score
- Davies–Bouldin Index
- Calinski–Harabasz Index
- Adjusted Rand Index (ARI)
- Normalized Mutual Information (NMI)
- Purity
- Reconstruction Error
- Log-Likelihood, AIC, BIC
- Confusion matrices and heatmaps

------------------------------------------------------------

Key Findings

- Low-dimensional representations (especially 2D) provide the best clustering results.
- Autoencoder latent space achieves better separability than PCA.
- GMM outperforms K-Means due to probabilistic modeling.
- Higher dimensions often reduce clustering quality despite better reconstruction.
- Non-linear and probabilistic methods capture the data structure more effectively.

------------------------------------------------------------

Requirements

- Python 3.x
- NumPy
- Matplotlib
- Seaborn
- scikit-learn (dataset and evaluation metrics only)

------------------------------------------------------------

Notes

- All algorithms implemented from scratch (no sklearn PCA, KMeans, or GMM).
- Random seed fixed for reproducibility.
- Full experiments, plots, and metrics are included in the notebook.

------------------------------------------------------------

Developed by Mohammed Yasser Mohammed
with classmates for a course assignment
email: es-mohamed.yasser2027@alexu.edu.eg
