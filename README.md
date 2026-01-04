# 🏖️ Weekend Getaway Ranker – Data Engineering Project

A Python-based recommendation engine that ranks **top weekend travel destinations in India** based on **user ratings, popularity, and time needed to visit**, taking a **Source City as input**.

This project demonstrates **data preprocessing, feature engineering, normalization, and ranking logic** using Pandas.

---

## 📌 Problem Statement

Build a recommendation system that:
- Takes a **Source City** as input
- Ranks **top weekend destinations**
- Uses **rating, popularity, and travel feasibility**
- Outputs top recommendations

Dataset used: **India’s Must-See Places**

---

## 🧠 Approach & Logic

The dataset does **not contain distance information**.  
To handle this realistically:

- **Time needed to visit (in hours)** is used as a proxy for weekend suitability
- Destinations requiring **less time** are ranked higher

### Scoring Formula

Final Score =
(0.4 × Normalized Rating) +
(0.4 × Normalized Popularity) +
(0.2 × Visit Time Score)

---

## 🛠️ Technologies Used

- Python 3.11
- Pandas
- NumPy

---

## 📂 Project Structure

Weekend Getaway Ranker/
│
├── Top Indian Places to Visit.csv
├── index.py
├── requirements.txt
└── README.md

---

## ▶️ How to Run the Project

### 1️⃣ Install dependencies
pip install -r requirements.txt

### 2️⃣ Run the script
python index.py

### 3️⃣ Enter Source City
Enter Source City: Delhi

---

## 📊 Sample Output

Top Weekend Getaways from Delhi:

Amber Fort | Jaipur | 3.0 hrs | Rating: 4.6 | Popularity: 1.2 | Score: 0.89  
Taj Mahal | Agra | 2.5 hrs | Rating: 4.7 | Popularity: 2.1 | Score: 0.88  

---

## ✅ Key Features

- User input–based recommendation
- Real-world data preprocessing
- Feature engineering without fake data
- Normalization for fair ranking
- Clean and readable code

---

## 🧪 Assumptions

- Distance data is not available in the dataset
- Visit time is used as a realistic substitute for weekend travel feasibility
- Same-city destinations are excluded from recommendations

---

## 🚀 Future Improvements

- Integrate Google Maps API for real distance
- Add budget-based filtering
- Add state-level recommendations
- Build a Streamlit web interface

---

## 👤 Author

Naimul Hossain  
BCA Graduate | Aspiring Data Engineer  
India 🇮🇳

---

## 📄 License

This project is for educational purposes only.
