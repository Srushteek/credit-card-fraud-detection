# Credit Card Fraud Detection

A Python-based Machine Learning project that identifies potentially fraudulent credit card transactions using a Random Forest classification model. The project includes data preprocessing, feature scaling, handling imbalanced data and a simple graphical user interface (GUI) for transaction predictions.

## Project Overview

Credit card fraud is a major concern in financial transactions. This project explores how machine learning can help distinguish between legitimate and fraudulent transactions by analysing transaction data.

The model is trained using a publicly available credit card transaction dataset and predicts whether a transaction is **Fraud** or **Not Fraud**.

## Features

- Data preprocessing and feature selection.
- Handling imbalanced transaction data using SMOTE.
- Feature scaling using StandardScaler.
- Fraud detection using Random Forest Classification.
- Saving the trained model and scaler using Joblib.
- GUI-based transaction prediction using Tkinter.
- Displaying prediction results through message boxes.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data handling and preprocessing |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning and feature scaling |
| Random Forest | Classification algorithm |
| SMOTE | Handling imbalanced datasets |
| Joblib | Saving and loading trained models |
| Tkinter | Graphical user interface |

## Dataset

The project uses a publicly available Credit Card Fraud Detection dataset from Kaggle.

The dataset contains transaction records with two classes:

- **Class 0:** Legitimate transactions
- **Class 1:** Fraudulent transactions

The `Time` and `Class` columns are excluded from the model input features, while the `Class` column is used as the target variable.

**Note:** The original dataset is not included in this repository. Download it separately and place it in the project directory.

## Project Workflow

1. **Data Preprocessing:** Load the transaction dataset and prepare the input features and target variable.
2. **Data Splitting:** Divide the dataset into training and testing sets.
3. **Feature Scaling:** Apply StandardScaler to standardise the input features.
4. **Handling Imbalanced Data:** Use SMOTE to address the imbalance between legitimate and fraudulent transactions in the training data.
5. **Model Training:** Train a Random Forest Classifier using the resampled training data.
6. **Model Saving:** Save the trained model and scaler using Joblib.
7. **Prediction:** Load the saved model and use the Tkinter GUI to enter transaction feature values and display the prediction.

## Project Structure

```text
credit-card-fraud-detection/
│
├── data_preprocessing.py
├── testing_with_model.py
├── fraud_detection_gui.py
├── fraud_detection_model.pkl
├── scaler.pkl
│
├── features.png
├── prediction.png
├── full result.png
├── cmd.png
│
└── README.md
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/Srushteek/credit-card-fraud-detection.git
```

**2. Navigate to the project directory**

```bash
cd credit-card-fraud-detection
```

**3. Install the required libraries**

```bash
pip install pandas numpy scikit-learn imbalanced-learn joblib
```

**4. Download the dataset**

Download the Credit Card Fraud Detection dataset from Kaggle and place the CSV file in your project directory.

Update the dataset file path in `data_preprocessing.py` to match your local file location.

**5. Train the machine learning model**

```bash
python data_preprocessing.py
```

This generates the trained model and scaler files.

**6. Run the graphical interface**

```bash
python fraud_detection_gui.py
```

Enter the required transaction feature values and click the Predict button to view the result.

## Screenshots

### Feature Information
![Feature Information](features.png)

### Fraud Detection Prediction
![Prediction Result](prediction.png)

### Application Output
![Application Output](full%20result.png)

## Learning Outcomes

Through this project, I gained practical experience in:

- Python programming and data preprocessing.
- Machine learning model development.
- Handling imbalanced datasets using SMOTE.
- Feature scaling and model persistence.
- Building a basic GUI using Tkinter.
- Testing a trained machine learning model.

## Disclaimer

This project was developed for academic and learning purposes. Its predictions should not be considered a substitute for professional financial fraud detection systems.
