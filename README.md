# Heart Disease Prediction

I used 13 health measurements to predict whether a patient has heart disease, and compared five machine learning models.

## Data
UCI Heart Disease dataset, Cleveland database: 303 patients and 14 variables (age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, resting ECG, maximum heart rate, exercise angina, ST depression, slope, number of vessels, thal, and the diagnosis).
- The original diagnosis goes from 0 to 4. I changed it to 0 (no disease) or 1 (disease).
- 6 patients had missing values, so I removed them. That leaves 297 patients.
- `heart.csv` is the cleaned file the notebook uses.

Source: https://archive.ics.uci.edu/dataset/45/heart+disease

Please credit the original investigators: Detrano, R., Janosi, A., Steinbrunn, W., Pfisterer, M., Schmid, J., Sandhu, S., Guppy, K., Lee, S., and Froelicher, V. (1989). International application of a new probability algorithm for the diagnosis of coronary artery disease. American Journal of Cardiology, 64, 304 to 310.

## What I did
- Explored the data with charts and a correlation matrix.
- Trained five models: Logistic Regression, KNN, SVC, Gaussian Naive Bayes and a neural network.
- Tuned each model with a grid search.
- Tested all of them on 20% of the data that the models never saw during training.

## Results (test set of about 60 patients)
| Model | Accuracy |
|---|---|
| KNN | 0.90 |
| SVC | 0.90 |
| Logistic Regression | 0.88 |
| Gaussian Naive Bayes | 0.88 |
| Neural Network | 0.87 |

The test set is small. One patient changes the accuracy by about 1.7 points, so the differences between the models are small too.

## Tools
Python, Pandas, NumPy, Scikit-learn, TensorFlow/Keras, Matplotlib, Seaborn

## How to run
1. Put `heart.csv` in the same folder as the notebook.
2. Install: `pip install pandas numpy scikit-learn tensorflow matplotlib "seaborn>=0.13"` (the charts need seaborn 0.13 or newer)
3. Open the notebook in Jupyter and choose Restart and Run All.
