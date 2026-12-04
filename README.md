# Iris Flower Classification – CodSoft Internship

## Project Overview
This project is part of my CodSoft Data Science Internship.

The Iris Flower Classification project uses Machine Learning to classify flowers into three species based on their sepal and petal measurements.

The three species are:
- Iris-setosa
- Iris-versicolor
- Iris-virginica

## Dataset
- Total original records: 150
- Records after removing duplicates: 147
- Input features: 4
- Target variable: species

### Features
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow
1. Loaded the Iris dataset.
2. Explored and understood the data.
3. Checked missing values and duplicate records.
4. Removed duplicate records.
5. Performed Exploratory Data Analysis (EDA).
6. Separated input features and target variable.
7. Split the dataset into training and testing sets.
8. Built and trained a Random Forest Classifier.
9. Evaluated the model using accuracy, confusion matrix, and classification report.
10. Saved the trained model.

## Model Used
Random Forest Classifier

## Model Performance
- Accuracy: 96.67%
- Training records: 117
- Testing records: 30
- Correct predictions: 29 out of 30

## Feature Importance
| Feature | Importance |
|---|---:|
| Petal Length | 44.31% |
| Petal Width | 41.47% |
| Sepal Length | 12.15% |
| Sepal Width | 2.08% |

Petal length and petal width were the most influential features in the trained model.

## Project Files
- `CODSOFT_Task3_Iris_Flower_Classification.ipynb` – Jupyter Notebook containing the complete implementation.
- `iris_classification_model.pkl` – Saved Random Forest model.

## Conclusion
The project successfully classifies Iris flowers into three species using a Random Forest Classifier. The model achieved 96.67% accuracy on the test dataset.

This project helped me understand data preprocessing, data visualization, classification algorithms, and model evaluation using Python.

## Internship
**CodSoft Data Science Internship – Task 3**
