# Phishing Email Detection System 📧🔐

## Overview
This project implements a machine learning–based phishing email detection system that classifies emails as **Phishing** or **Legitimate** using Natural Language Processing (NLP). The model analyzes the **complete email content**, improving accuracy compared to subject-only approaches.

An interactive **Gradio web interface** is included for real-time email classification.

---

## Features
- Email text preprocessing and cleaning
- TF-IDF feature extraction
- Multiple machine learning classifiers
- High accuracy phishing detection
- Interactive web interface using Gradio
- Lightweight and easy to run locally

---

## Tech Stack
- Python
- Pandas, NumPy
- NLTK
- Scikit-learn
- Gradio

---

## Dataset
The dataset contains labeled email samples:
- `0` → Legitimate Email
- `1` → Phishing Email

Emails are preprocessed and converted into numerical features using TF-IDF before training.

---

## Preprocessing Steps
- Convert text to lowercase
- Remove URLs
- Remove special characters and numbers
- Remove English stopwords using NLTK

---

## Machine Learning Models Used
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Each model is trained and evaluated using accuracy, confusion matrix, and classification report.

---

## Installation & Setup

### 1. Install Required Libraries
```bash
pip install pandas numpy nltk scikit-learn gradio
```

### 2. Download NLTK Stopwords
```bash
import nltk
nltk.download('stopwords')
```

### 3. Run the Notebook
Open and execute:
```bash
PhishingEmailDetector.ipynb
```

### 4. Launch the Web App
After running the notebook, a Gradio interface will start locally.
Paste any email content to check whether it is phishing or legitimate.
