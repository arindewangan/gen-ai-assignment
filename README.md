# Machine Learning Projects Collection

This repository contains three comprehensive machine learning projects demonstrating various techniques in data science and artificial intelligence.

## Author
**Arin Dewangan**  
Date: 2025

## Projects Overview

### 1. Graduate Admission Prediction 🎓
**Notebook:** `graduate_admission_analysis.ipynb`  
**Dataset:** `admission_dataset.csv`

This project predicts the likelihood of graduate school admission based on various academic and personal factors:
- **Features:** GRE Score, TOEFL Score, University Rating, SOP, LOR, CGPA, Research Experience
- **Target:** Chance of Admission (0-1 probability)
- **Techniques:** Regression analysis, feature correlation, data visualization
- **Goal:** Help prospective students understand admission probability based on their profile

### 2. Customer Churn Prediction 📊
**Notebook:** `customer_churn_prediction.ipynb`  
**Dataset:** `churn_dataset.csv`

This project identifies customers likely to churn (leave the service) using machine learning:
- **Features:** Demographics, account info, service usage patterns
- **Target:** Binary classification (Churn/No Churn)
- **Techniques:** Classification algorithms, feature engineering, model evaluation
- **Goal:** Enable proactive customer retention strategies

### 3. MNIST Digit Classification 🔢
**Notebook:** `mnist_digit_classifier.ipynb`  
**Dataset:** Built-in MNIST dataset

This project implements a neural network to classify handwritten digits:
- **Features:** 28x28 pixel grayscale images
- **Target:** Digit classification (0-9)
- **Techniques:** Deep learning, neural networks, image processing
- **Goal:** Achieve high accuracy in digit recognition

## Technologies Used
- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Matplotlib & Seaborn** - Data visualization
- **Scikit-learn** - Machine learning algorithms
- **TensorFlow/Keras** - Deep learning framework

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [repository-url]
   cd gen-ai-assignment-2
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebooks:**
   - Open Jupyter Notebook or JupyterLab
   - Navigate to the project directory
   - Open any of the `.ipynb` files
   - Run cells sequentially

## Project Structure
```
gen-ai-assignment-2/
├── graduate_admission_analysis.ipynb  # Graduate admission prediction analysis
├── customer_churn_prediction.ipynb    # Customer churn prediction model
├── mnist_digit_classifier.ipynb       # MNIST digit classification
├── admission_dataset.csv              # Graduate admission dataset
├── churn_dataset.csv                  # Customer churn dataset
└── README.md                          # Project documentation
```

## Key Insights & Results

Each notebook provides detailed analysis including:
- Exploratory Data Analysis (EDA)
- Data preprocessing and cleaning
- Feature engineering and selection
- Model training and evaluation
- Performance metrics and visualization
- Conclusions and recommendations

## Future Enhancements
- Hyperparameter tuning for better model performance
- Advanced feature engineering techniques
- Ensemble methods for improved accuracy
- Real-time prediction capabilities
- Web application deployment

## License
This project is for educational purposes and personal portfolio demonstration.

---
*Feel free to explore the notebooks and datasets. Each project demonstrates different aspects of machine learning and data science workflows.*