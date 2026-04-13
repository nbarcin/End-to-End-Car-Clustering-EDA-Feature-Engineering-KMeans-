# 🚗 Car Clustering Analysis (KMeans)

## 📌 Overview
This project focuses on grouping cars into meaningful clusters using **unsupervised learning techniques**.  

Clustering is used to identify patterns and similarities in data without predefined labels. In this project, we apply clustering algorithms to segment cars based on their characteristics such as price, mileage, and technical specifications.

---

## 📊 Dataset Information

The dataset contains **804 observations** and **12 features**, including:

- **Price**
- **Mileage**
- **Make, Model, Trim, Type**
- **Cylinder, Liter**
- **Doors**
- **Cruise, Sound, Leather**

The dataset includes both **numerical and categorical variables**, which are preprocessed before applying clustering algorithms.

---

## ⚙️ Project Workflow

### 1️⃣ Data Analysis (EDA)
- Distribution analysis
- Correlation analysis
- Visualization of key features

### 2️⃣ Data Preprocessing
- Encoding categorical variables
- Feature scaling (Normalization)
- Preparing data for clustering

### 3️⃣ Clustering
- Applied **KMeans algorithm**
- Tested multiple cluster values

### 4️⃣ Optimal Cluster Selection
- **Elbow Method** → Identified optimal number of clusters  
- **Silhouette Score** → Validated cluster quality  

---

## 📈 Results

- Optimal number of clusters: **k = 4**
- Clusters show meaningful separation based on car features
- Silhouette score confirms good cluster structure

---

## 🧠 Key Concepts

- Unsupervised Learning
- KMeans Clustering
- Elbow Method
- Silhouette Analysis
- Feature Scaling

---

## 🔥 Key Insights

- Cars can be grouped into distinct segments based on features  
- Optimal clustering improves interpretability  
- Proper preprocessing is critical for clustering performance  

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Yellowbrick
- Seaborn
- Matplotlib
## ⭐ If you like this project
Give it a ⭐ on GitHub!
