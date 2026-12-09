# 🍔 Food Consumption Analysis Using K-Means Clustering

## 📌 Project Overview

This project focuses on analyzing the food consumption habits of people, particularly their preferences for Fast Food and Healthy Food.

A synthetic dataset containing 200 records and 5 columns is created using Python. K-Means Clustering is applied to group people based on their age and weekly food consumption patterns.

## 🎯 Project Objectives

- Analyze people's food consumption habits.
- Compare Fast Food and Healthy Food consumption.
- Identify patterns based on age and weekly consumption.
- Group people into three clusters using K-Means.
- Visualize clusters using scatter plots.
- Compare food consumption across different clusters.

## 📊 Dataset Information

**Dataset Name:** Fast Food and Healthy Food Dataset

**Number of Rows:** 200

**Number of Columns:** 5

### Dataset Columns

| Column | Description |
|---|---|
| Person_ID | Unique person identification |
| Age | Age of the person |
| Gender | Male or Female |
| Food_Type | Fast Food or Healthy Food |
| Weekly_Consumption | Number of times food is consumed per week |

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## ⚙️ Machine Learning Algorithm

**K-Means Clustering**

K-Means is an unsupervised machine learning algorithm used to group similar data points into clusters.

In this project:
- Number of clusters: 3
- Features used: Age and Weekly_Consumption
- StandardScaler is used for feature scaling.

### Cluster Categories

1. Cluster 0 – Low Food Consumption
2. Cluster 1 – Moderate Food Consumption
3. Cluster 2 – High Food Consumption

*Cluster labels are provisional and should be assigned based on the actual average consumption of each cluster.*

## 📈 Data Visualization

The project includes:

1. Scatter Plot of K-Means Clusters.
2. Bar Graph comparing Fast Food and Healthy Food consumption.
3. Cluster-wise comparison of food consumption.

## 🚀 How to Run the Project

1. Download or clone this repository.
2. Open Google Colab.
3. Upload the Python notebook.
4. Run the dataset generation code.
5. Execute the data visualization code.
6. Run the K-Means clustering algorithm.
7. Observe the generated graphs and results.

## 📂 Project Files

- `Fast_Food_and_Healthy_Food_Dataset.csv` – Synthetic dataset.
- `Food_Consumption_Analysis.ipynb` – Python notebook containing dataset generation, visualization, and clustering.
- `README.md` – Project documentation.

## 📝 Conclusion

This project demonstrates how unsupervised machine learning can be used to analyze food consumption patterns and group people based on similarities in their age and weekly consumption habits.

The analysis helps visualize differences in food preferences and understand consumption patterns through data visualization and K-Means clustering.

## ⚠️ Disclaimer

The dataset used in this project is synthetically generated for educational and demonstration purposes. It does not represent actual survey data or real-world dietary behaviour.

## 👨‍💻 Author

Created as a Python Data Analysis and Unsupervised Machine Learning project.
