# heart-disease-prediction
Compares five machine learning models (logistic regression, KNN, SVC, Naive Bayes, neural network) to predict heart disease from clinical data in the UCI Cleveland dataset.

## Data
UCI Heart Disease dataset, Cleveland database: 303 patients, 14 variables (age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, resting ECG, maximum heart rate, exercise angina, ST depression, slope, number of vessels, thal, and the diagnosis).
- The original diagnosis scale of 0 to 4 was turned into 0 (no disease) and 1 (disease).
- 6 patients with missing values were removed, leaving 297 patients.
- `heart.csv` is the cleaned file used by the notebook.

Source: https://archive.ics.uci.edu/dataset/45/heart+disease

Please credit the original investigators: Detrano, R., Janosi, A., Steinbrunn, W., Pfisterer, M., Schmid, J., Sandhu, S., Guppy, K., Lee, S., and Froelicher, V. (1989). International application of a new probability algorithm for the diagnosis of coronary artery disease. American Journal of Cardiology, 64, 304 to 310.

## What it does
- Explores the data with charts and a correlation matrix.
- Trains Logistic Regression, KNN, SVC, Gaussian Naive Bayes and a neural network.
- Tunes each model with a grid search and tests all models on a held out 20% of the data.

## Results (test set of about 60 patients)
| Model | Accuracy |
|---|---|
| KNN | 0.90 |
| SVC | 0.90 |
| Logistic Regression | 0.88 |
| Gaussian Naive Bayes | 0.88 |
| Neural Network | 0.87 |

With a test set this small, one patient changes accuracy by about 1.7 points, so the differences between models are small.

## Tools
Python, Pandas, NumPy, Scikit-learn, TensorFlow/Keras, Matplotlib, Seaborn

## How to run
1. Put `heart.csv` in the same folder as the notebook.
2. Install: `pip install pandas numpy scikit-learn tensorflow matplotlib "seaborn>=0.13"`
3. Open the notebook in Jupyter and choose Restart and Run All.
