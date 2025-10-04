# 🎬 Movie Recommendation System (Collaborative Filtering)

This project implements a **Collaborative Filtering Movie Recommendation System** using the **MovieLens dataset**.  
It explores three major recommendation techniques:

- **User-Based Collaborative Filtering** using nearest neighbors
- **Item-Based Collaborative Filtering** using cosine similarity
- **Matrix Factorization (SVD)** using the `scikit-surprise` library

The goal is to predict movie ratings and recommend similar movies to users based on their preferences.

---

## 🚀 Features

- Data preprocessing and cleaning of the MovieLens dataset
- Multiple collaborative filtering methods (User-based, Item-based, SVD)
- Model evaluation with **RMSE** and **MAE**
- Visualization of rating distributions and results
- Easily extendable to hybrid models (add TF-IDF or metadata later)

---

## 🧠 Technologies Used

- **Python 3.10+**
- **pandas**, **NumPy**, **scikit-learn**
- **scikit-surprise**
- **matplotlib**, **seaborn**

---

## 📊 Dataset

This project uses the [**MovieLens 100K dataset**](https://grouplens.org/datasets/movielens/100k/).  
It contains **100,000 movie ratings** from **943 users** on **1,682 movies**.

To use it:

1. Download and unzip the dataset from the above link.
2. Update the file path in the notebook where the `.data` files are loaded.

---

## 🧾 Example Algorithms

- **User-Based CF:** Finds similar users and recommends movies they liked.
- **Item-Based CF:** Finds similar movies and recommends based on movie similarity.
- **SVD:** Matrix factorization that learns latent user and item features.

---

## 📈 Evaluation Metrics

- **RMSE (Root Mean Squared Error)**
- **MAE (Mean Absolute Error)**

---

## 🧩 Future Enhancements

- Add **content-based filtering** (TF-IDF on movie genres/tags)
- Combine models into a **hybrid recommender**
- Integrate a **web interface** using Streamlit or Gradio
