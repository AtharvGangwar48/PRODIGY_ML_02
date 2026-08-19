# Customer Segmentation using K-Means Clustering

This repository implements a **Customer Segmentation System** using the **K-Means Clustering** algorithm on the **Mall Customer Segmentation** dataset. It segments retail store customers based on their demographic profile and purchasing behavior (annual income and spending score) to help design targeted marketing strategies.

---

## 🚀 Key Features

1. **Jupyter Notebook (`task2.ipynb`)**
   - **Exploratory Data Analysis (EDA):** Analyzes the distributions of Age, Annual Income, and Spending Score, along with Gender distributions.
   - **Optimal Cluster Finder:** Implements the **Elbow Method** using Within-Cluster Sum of Squares (WCSS) and **Silhouette Scores** to find the optimal number of customer segments ($K$).
   - **K-Means Clustering:** Groups customers into distinct clusters using `scikit-learn`'s `KMeans`.
   - **Interactive 3D Visualizations:** Visualizes customer segments across multiple dimensions (Age, Income, and Spending Score) using Plotly and Matplotlib/Seaborn.

---

## 📁 Project Structure

```bash
PRODIGY_ML_02/
├── .gitignore         # Git ignore rules for system & Jupyter cache files
├── README.md          # Project documentation (this file)
└── task2.ipynb        # Jupyter notebook containing training and evaluation
```

---

## 🛠️ Installation & Setup

### 1. Open the Directory
Make sure your terminal is in the project directory:
```bash
cd PRODIGY_ML_02
```

### 2. Install Dependencies
Run the installation command to ensure you have the required packages:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn plotly
```

---

## 📖 How to Run

Open and run all cells in [task2.ipynb](task2.ipynb) using Jupyter Lab, Jupyter Notebook, or your IDE's interactive environment:
```bash
jupyter notebook task2.ipynb
```

---

## 👥 Customer Features Analyzed

The clustering model groups mall customers based on:
- **Age:** Customer age distribution.
- **Annual Income (k$):** Annual earnings of the customer in thousands of dollars.
- **Spending Score (1-100):** A score assigned by the mall based on customer behavior and spending history.
