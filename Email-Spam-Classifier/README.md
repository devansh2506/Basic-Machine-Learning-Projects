# Email Spam Classifier

This project builds a machine learning model to classify emails or SMS messages as either Spam or Ham (Not Spam). The goal is to automatically filter out unsolicited or malicious messages.

## Dataset
The dataset contains text messages labeled as `ham` or `spam`. 

## Data Processing
1. **Data Cleaning:** Missing values and duplicate rows were removed to ensure data quality. Unnecessary columns were dropped.
2. **Exploratory Data Analysis (EDA):** Analyzed the distribution of the target classes. The dataset was found to be imbalanced, which is typical for spam detection tasks.
3. **Feature Engineering:** Extracted features such as the number of characters, words, and sentences using `nltk`.
4. **Text Preprocessing:** Tokenization, lowercasing, removal of special characters, and stop words were performed to clean the text data before feeding it to the model.

## Model
The text data was converted into numerical vectors, which were then used to train a classification model to distinguish between spam and ham messages effectively.

## Results
The model successfully identifies spam messages with high accuracy, helping to automate the filtering process.
