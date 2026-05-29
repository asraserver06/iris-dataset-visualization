# 🌸 Task 1: Exploring and Visualizing the Iris Dataset

**DevelopersHub Corporation — AI/ML Engineering Internship**
**Intern:** Asra Arshad

---

## 📌 Objective

Learn how to load, inspect, and visualize a dataset to understand data trends and distributions using the classic **Iris Dataset**.

---

## 📂 Dataset

| Property | Detail |
|----------|--------|
| **Name** | Iris Dataset |
| **Source** | Built-in via `seaborn.load_dataset('iris')` |
| **Rows** | 150 samples |
| **Features** | 4 numeric features + 1 target class |
| **Classes** | Setosa, Versicolor, Virginica |

### Feature Descriptions
| Feature | Description |
|---------|-------------|
| `sepal_length` | Sepal length in cm |
| `sepal_width` | Sepal width in cm |
| `petal_length` | Petal length in cm |
| `petal_width` | Petal width in cm |
| `species` | Flower species (target) |

---

## 🛠️ Tools & Libraries

| Library | Purpose |
|---------|---------|
| `pandas` | Data loading and manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Base plotting |
| `seaborn` | Statistical visualization |

---

## 📓 Notebook

👉 [`task1_iris_visualization.ipynb`](task1_iris_visualization.ipynb)

### What's Inside:
1. **Data Loading** — Load via seaborn, inspect with `.head()`, `.info()`, `.describe()`
2. **Missing Value Check** — Confirm data cleanliness
3. **Scatter Plots** — Pairplot & sepal vs petal feature scatter
4. **Histograms** — Value distributions per species
5. **Box Plots** — Outlier detection per feature
6. **Correlation Heatmap** — Feature correlation analysis

---

## 📊 Visualizations

### Pairwise Scatter Plot
![Pairplot](scatter_pairplot.png)

### Sepal vs Petal Scatter
![Scatter](scatter_sepal_petal.png)

### Feature Distributions (Histograms)
![Histograms](histograms_distributions.png)

### Box Plots (Outlier Detection)
![Boxplots](boxplots_outliers.png)

### Correlation Heatmap
![Heatmap](correlation_heatmap.png)

---

## 🔍 Key Findings

| Finding | Detail |
|---------|--------|
| **Dataset shape** | 150 rows × 5 columns — no missing values |
| **Best separating features** | Petal length & petal width |
| **Easiest species to classify** | Setosa is perfectly linearly separable |
| **Overlapping classes** | Versicolor & Virginica overlap in sepal features |
| **Strongest correlation** | Petal length ↔ Petal width (r = 0.96) |
| **Outliers detected** | Setosa has a few outliers in `sepal_width` |

---

## 🚀 How to Run

```bash
# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch Jupyter
jupyter notebook task1_iris_visualization.ipynb
```

---

## 💡 Conclusion

The Iris dataset is clean, balanced, and ideal for learning data visualization. **Petal features are far more discriminative than sepal features** for classifying iris species. Any classification model would likely achieve >95% accuracy using petal measurements alone.

---

*Submitted for DevelopersHub Corporation AI/ML Engineering Internship — Due: June 5, 2026*
