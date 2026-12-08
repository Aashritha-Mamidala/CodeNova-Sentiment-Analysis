# Movie & Product Review Sentiment Analysis

## Project Overview
This project focuses on building a Sentiment Analysis model using Natural Language Processing (NLP) and Machine Learning.

The model analyses text reviews and classifies them into two categories:
- Positive
- Negative

Three review datasets from IMDb, Amazon, and Yelp were combined to train and evaluate the models.

## Dataset
The project uses the UCI Sentiment Labelled Sentences Dataset.

Datasets used:
- IMDb Reviews
- Amazon Product Reviews
- Yelp Reviews

Total records used: 2,748

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Natural Language Processing (NLP)
- TF-IDF Vectorization
- Jupyter Notebook

## Project Workflow

1. Imported the required Python libraries.
2. Loaded and combined the three review datasets.
3. Checked dataset shape, missing values, and sentiment distribution.
4. Preprocessed text by converting it to lowercase, removing punctuation, and removing stop words.
5. Split the dataset into 80% training data and 20% testing data.
6. Converted text into numerical features using TF-IDF.
7. Trained two machine learning models:
   - Logistic Regression
   - Multinomial Naive Bayes
8. Evaluated both models using accuracy, precision, recall, and F1-score.
9. Generated a confusion matrix and classification report.
10. Tested the final model using custom reviews.

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 79.09% | 80.68% | 76.90% | 78.74% |
| Multinomial Naive Bayes | 79.82% | 79.02% | 81.59% | 80.28% |

### Best Performing Model
Multinomial Naive Bayes performed better overall based on its accuracy and F1-score.

## Custom Review Testing

The model was tested using custom reviews.

**Positive Review:**
"This movie was absolutely amazing and I loved it!"

Prediction: Positive
Confidence: 89.41%

**Negative Review:**
"The movie was boring, disappointing and a complete waste of time."

Prediction: Negative
Confidence: 95.41%

## Project Files

- `Sentiment_Analysis.ipynb` – Complete analysis and model training.
- `imdb_labelled.txt` – IMDb review dataset.
- `amazon_cells_labelled.txt` – Amazon review dataset.
- `yelp_labelled.txt` – Yelp review dataset.
- `sentiment_model.pkl` – Saved Multinomial Naive Bayes model.
- `tfidf_vectorizer.pkl` – Saved TF-IDF vectorizer.

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter joblib
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `Sentiment_Analysis.ipynb`.
5. Run the notebook cells sequentially.

## Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can be used to classify movie and product reviews based on sentiment.

Among the two models evaluated, Multinomial Naive Bayes achieved the best overall performance, with an accuracy of approximately 79.82%.

The project helped explore text preprocessing, TF-IDF feature extraction, model training, and performance evaluation.