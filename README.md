# ATG_IrisClassification
Iris flower classification using KNN and Decision Tree

# ATG_IrisClassification

Iris flower classification project, completed as **Task 1** of the Data Science Internship at **AI Tech Gen Technologies**.

## Objective
Predict the species of an Iris flower (setosa, versicolor or virginica) from its sepal and petal measurements.

## Dataset
- 150 flowers, 50 of each species
- 4 features: sepal length, sepal width, petal length, petal width
- No missing values

## Steps Followed
1. Loaded the dataset with Scikit-learn
2. Explored the data with scatter plots, a pair plot and a box plot
3. Split the data into 80% training and 20% testing
4. Trained two models: K-Nearest Neighbors and Decision Tree
5. Evaluated them using accuracy, a classification report and a confusion matrix

## Results
| Model | Accuracy |
|-------|----------|
| KNN (k=5) | ___% |
| Decision Tree | ___% |

## Key Insights
- Setosa is easily separated from the other two species.
- Versicolor and virginica overlap slightly, causing occasional mistakes.
- Petal length and petal width are the most important features.

## Tools Used
Python, Pandas, Matplotlib, Seaborn, Scikit-learn

## How to Run
1. Open `ATG_IrisClassification.ipynb` in Google Colab or Jupyter Notebook.
2. Run all cells from top to bottom.
