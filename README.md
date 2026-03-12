# Sentiment Analysis MLOPs

An end-to-end MLOPs pipeline that analyzes YouTube comments sentiment in real-time through chrome plugin extension.

## setup


## Dataset:
[Youtube Comments Dataset - by Atif Ali AK](https://www.kaggle.com/datasets/atifaliak/youtube-comments-dataset/data)

## Preprocessing

### Data Cleaning
- **Handle Missing Values** - Identify and remove rows with null values in comments
- **Remove Duplicates** - Drop duplicate rows from the dataset
- **Remove Empty Comments** - Filter out comments with only whitespace

### Sentiment Encoding
- Convert sentiment labels to numeric values:
  - Positive: 1
  - Neutral: 0
  - Negative: -1

### Text Normalization
1. **Lowercase Conversion** - Convert all comments to lowercase for consistency
2. **Remove Extra Spaces** - Strip leading and trailing whitespace
3. **Check for Special Content** - Identify and handle newlines and URLs in comments
4. **Remove Special Characters** - Remove non-alphanumeric characters except basic punctuation (!, ?, ., ,)

### Text Processing
1. **Stop Word Removal** - Remove common English stop words, while preserving important sentiment words (not, but, however, no, yet)
2. **Lemmatization** - Normalize words to their base form using WordNetLemmatizer

### Exploratory Data Analysis (EDA)
1. **Sentiment Distribution** - Visualize the distribution of positive, neutral, and negative comments
2. **Word Count Analysis** - Calculate and visualize word count statistics across sentiment categories
3. **Stop Words Analysis** - Count and visualize the most common stop words
4. **Character Length Analysis** - Analyze comment length in characters
5. **Punctuation Analysis** - Count punctuation marks in comments
6. **N-gram Analysis** - Extract and visualize top 25 bigrams and trigrams
7. **Word Cloud** - Generate word cloud visualization of all comments
8. **Word-Sentiment Distribution** - Analyze top 25 most common words broken down by sentiment category
