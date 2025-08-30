# Cyber Hacking Breaches Prediction and Detection Using Machine Learning  

## 📌 Project Overview  
In today’s digital era, cybersecurity threats are becoming increasingly sophisticated and frequent, making it crucial to develop automated systems for predicting and detecting cyber hacking breaches.  
This project leverages **Machine Learning techniques**, particularly the **Random Forest Classifier**, to detect potential breaches using a carefully curated dataset.  

The system is designed to analyze URLs and classify them as **legitimate or malicious**, thereby reducing the risks of data theft, identity fraud, and financial loss.  

---

## 🔹 Features  
- Random Forest Classifier trained on **5457 URLs** with **87 extracted features**  
- Achieves **99% training accuracy** and **91% test accuracy**  
- Balanced dataset: **50% legitimate and 50% malicious URLs**  
- Real-time prediction of suspicious URLs  
- Flask-based web interface for user interaction  
- Scalable design for handling large datasets  

---

## 🔹 System Architecture  
1. **Data Collection** → 5457 URLs (legitimate + phishing)  
2. **Feature Extraction** → 87 security-related features  
3. **Data Preprocessing** → Handle missing values, balance dataset  
4. **Model Training** → Random Forest Classifier  
5. **Prediction** → Classify input URLs as legitimate or malicious  
6. **Web App** → Flask-based interface for predictions  

---

## 🔹 Technologies Used  
- Python 3.8+  
- Flask (Web framework)  
- Scikit-learn (Machine Learning)  
- Pandas, NumPy (Data preprocessing)  
- Matplotlib / Seaborn (Visualization)  

---

## 🔹 Results  

| Algorithm                | Accuracy |  
|---------------------------|----------|  
| Decision Tree             | 90.86%   |  
| Random Forest             | 91.80%   |  
| K-Means                   | 94.19%   |  
| Multi-Layer Perceptron    | **98.72%** |  

👉 Random Forest proved effective, but **MLP achieved the highest accuracy** in breach prediction.  

---

## 🔹 Advantages of Proposed System  
✅ High accuracy in detecting cyber threats  
✅ Adaptability to new and evolving attack patterns  
✅ Balanced dataset for unbiased predictions  
✅ Reduced false positives compared to traditional methods  
✅ Real-time URL classification with Flask web app  
✅ Scalable for large-scale cybersecurity applications  

---

## 🔹 Installation & Usage  

Clone the repository:  
```bash
git clone https://github.com/riddhimapaliwal/Cyber-Hacking-Breach-Detection.git
cd Cyber-Hacking-Breach-Detection
