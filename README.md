# 🏦 Customer Churn Prediction

##  Overview  
This project predicts whether a bank customer will **exit (churn)** or **stay** using **Deep Learning (Neural Networks)**.  
Since the dataset is imbalanced (more customers stay than leave), we applied resampling techniques like **SMOTE** to improve model performance.

---

##  Dataset  
The dataset is sourced from Kaggle:  
**[Bank Customer Churn Prediction Dataset](https://www.kaggle.com/datasets/shubhammeshram579/bank-customer-churn-prediction/data)**

It includes the following features:  

- `CreditScore` → Customer’s credit score  
- `Gender` → Male / Female  
- `Age` → Customer’s age  
- `Tenure` → Number of years the customer has stayed  
- `Balance` → Customer's bank balance  
- `NumOfProducts` → Number of bank products used  
- `HasCrCard` → Whether the customer has a credit card (0 / 1)  
- `IsActiveMember` → Whether the customer is an active member (0 / 1)  
- `EstimatedSalary` → Estimated yearly salary  
- `Geography_Germany` → One-hot encoded feature  
- `Geography_Spain` → One-hot encoded feature  
- **Target → `Exited` (0 = Stayed, 1 = Churned)**  

---

##  Model & Techniques
- **Preprocessing**:  
  - Drop irrelevant columns (`RowNumber`, `CustomerId`, `Surname`)  
  - Handle missing values  
  - Encode categorical features (Label Encoding for `Gender`, One-Hot for `Geography`)  
  - Balance the dataset using **SMOTE**  
  - Standardize features using `StandardScaler`

- **Neural Network Architecture**:  
  - Input Layer → flatten the 11 features  
  - Hidden Layers → two Dense layers (30 neurons each, ReLU activation)  
  - Output Layer → one neuron with Sigmoid activation  
  - Loss: `binary_crossentropy` | Optimizer: `adam` | Metric: `accuracy`

---

##  Results  

- **Accuracy**: ~85%  
- Model performance improved significantly after applying SMOTE, with better detection of churn cases.

---

##  Installation  

Clone the repository:  
```bash
git clone https://github.com/AyaAbdelwahabAbdelhafez/Bank-Customer-Churn-Prediction.git
cd Customer_Churn_Prediction
