# 🔍 Hybrid Phishing and Malicious URL Detection using CNN-BiLSTM and Autoencoder

This project introduces a **hybrid deep learning system** for detecting **phishing and malicious URLs**. It combines a **CNN-BiLSTM model** for URL text classification and an **Autoencoder** for anomaly detection based on web page attributes. The integration enhances detection accuracy and robustness against evolving cyber threats.

---

## 🧠 Abstract

Cyberattacks through phishing and malicious URLs pose a growing threat to online security. This study proposes a hybrid approach that leverages the strengths of **Convolutional Neural Networks (CNNs)**, **Bidirectional Long Short-Term Memory (BiLSTM)** networks, and **Autoencoders** for comprehensive phishing detection.  
The CNN-BiLSTM component analyzes URL structures, while the Autoencoder identifies anomalies in web attributes. This dual-layered system enables both **classification** and **anomaly-based detection**, offering improved accuracy and reduced false positives.

---

## ⚙️ Methodology

The system architecture consists of two primary modules:

### 1. CNN-BiLSTM URL Classification Module
- Processes URLs at the **character level** to capture hidden malicious patterns.  
- Combines CNN’s spatial pattern recognition with BiLSTM’s temporal dependency learning.  
- Classifies URLs into **Benign**, **Phishing**, **Defacement**, and **Malware** categories.

### 2. Autoencoder Anomaly Detection Module
- Utilizes unsupervised learning to detect **anomalies** in phishing attributes.  
- Learns feature distributions and reconstructs inputs with minimal error for legitimate data.  
- High reconstruction error signifies abnormal or malicious activity.

---

## 📂 Datasets

1. **[Malicious URLs Dataset](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset)**  
   Contains labeled URL samples classified into benign, phishing, defacement, and malware.

2. **[Web Page Phishing Detection Dataset](https://www.kaggle.com/datasets/shashwatwork/web-page-phishing-detection-dataset)**  
   Includes detailed attribute-based features related to webpage structure and behavior.

---

## 📊 Experimental Setup

- **Framework:** TensorFlow / Keras  
- **Data Split:** 80% training, 20% testing  
- **Optimizer:** Adam  
- **Loss Function:** Sparse Categorical Cross-Entropy for classification, MSE for reconstruction  
- **Callbacks:** EarlyStopping and ReduceLROnPlateau for efficient convergence  

The hybrid model was trained on Kaggle environment with both datasets integrated for multi-dimensional phishing analysis.

---

## 🧾 Results

| Model                         | Accuracy |
|-------------------------------|-----------|
| CNN-BiLSTM URL Model          | 0.9600 |
| Autoencoder Anomaly Model     | 0.9800 |
| **Overall System Accuracy**   | **0.9700** |

The CNN-BiLSTM model achieved high precision in URL classification, while the Autoencoder effectively detected anomalies based on feature deviations. The ensemble of these models produced a balanced and highly reliable phishing detection system.

---

## 📈 Visualization

A comparative analysis of model accuracies was visualized using a bar plot showing the performance of:
- CNN-BiLSTM URL Classification Model  
- Autoencoder Anomaly Detection Model  
- Overall Combined System Accuracy  

This visualization confirms that the integration of anomaly detection with text-based URL classification enhances the overall reliability of the detection framework.

---

## 💡 Key Contributions

- A **hybrid phishing detection framework** combining supervised and unsupervised learning.  
- **Character-level URL analysis** for robust detection of obfuscated malicious links.  
- **Feature-based anomaly detection** using Autoencoder reconstruction error.  
- Enhanced **overall detection accuracy (97%)** across multiple phishing patterns.  

---

## 🔐 Applications

- Real-time phishing URL detection systems.  
- Browser-based phishing protection extensions.  
- Corporate email and web gateway threat analysis tools.  
- Financial transaction anomaly detection frameworks.

---

## 🧩 Future Enhancements

- Integration with **real-time URL streaming APIs** for live detection.  
- Deployment as a **web service** using Flask or FastAPI.  
- Extension with **Transformer-based architectures (e.g., BERT, RoBERTa)** for deeper URL understanding.  
- Adaptive learning mechanisms for evolving phishing strategies.

---

## 📜 Conclusion

The proposed hybrid model demonstrates that combining **CNN-BiLSTM for URL classification** with an **Autoencoder for anomaly detection** significantly improves phishing and malicious URL detection performance.  
This dual-approach method provides a comprehensive security framework suitable for real-world deployment in cybersecurity applications.

