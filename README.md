**Objectives:**

To predict the movie **GENRE** based on an **NLP analysis** of the **plot of the MOVIE**.

Predicting the genre of movies based on **plot text** is a classic **natural language processing (NLP)** task. 

Here's a general outline of the steps we can take to approach this project. In the following, the chapters are as follows:

Data Collection, Install and import necessary framework and libraries, load the Data, Exploratory Data Analysis (EDA), Data Preprocessing, Save & Load the Database, Analyze Genre Distribution by other features, Feature Engineering, Model Selection, Model Training, Model Evaluation, Hyper parameter Tuning, Interpretability, Deployment, and Continuous Improvement by Choosing a pre-trained model (Word2Vec embedding from Google News).

**Data Collection:**

The dataset is here: [Kaggle](https://www.kaggle.com/datasets/jrobischon/wikipedia-movie-plots)

**Data Understanding:**
In my dataset there are **34886 rows** and **8 columns**.

The columns name describe: **Release Year, Title, Origin/Ethnicity, Director, Cast, Genre, Wiki Page and Plot**.

**Handling non-English characters:**

There are some rows with characters from other languages.

1. **Remove Non-English Characters**
2. **Detect Language and Filter Non-English Rows**
3. **Translate Non-English Text to English (if relevant)**

I have selected **first way**.

**Cleaning Data Frame:**

In the next step I started to clean my data.

Created **three new empty columns** in the data frame.(**plot_clean, nlp_clean, no_token**)

Use a function for cleaning and, applied to all rows in the DataFrame.

Save the cleaned version of the text in new columns.

**Calculate Correlations Between Release Year and Genre Popularity:**

I calculated correlations between 
the **Release Year** and each **genre’s count** to assess how it correlates with **specific genres** numerically.

**Machine Learning Part:**

Separate known and unknown genres. Vectorising the text data (using **TF-IDF** in this case).

**Handling Class Imbalance:**

Since our genres are **imbalanced**, we can address this in a couple of ways:

 - **Class Weighting:** For models like SVM or Logistic Regression, 
we can assign class weights to penalize the misclassification of minority classes.

 - **Resampling:** Use techniques like **oversampling** (e.g., **SMOTE**) or 
**Under sampling** to balance the classes in the training data.

* *First way:*

 I used **class_weight** with **Logistic Regression**.

* *Second way:*

 Alternatively, we could use **SMOTE** for **oversampling minority** classes if class weighting is not sufficient.

\
**Choosing a pre-trained model (Word2Vec embeddings from Google News):**

Here are a few **popular pre-trained Word2Vec embeddings** we might consider:

**Google News Word2Vec, FastText Word2Vec, GloVe (Global Vectors for Word Representation), Word2Vec by SpaCy, ConceptNet Numberbatch.**

In my project I have used **Google News Word2Vec**.

\
**Define a XGBoost Model:**

I specified 108 combinations **(3 x 3 x 3 x 2 x 2 from the parameter grid)**.

I am using 5-fold cross-validation. 

Total model fits: 108 × 5 = 540.

Based on my log, one fold for a parameter combination takes about 6.9 minutes.

Time per combination = 6.9 minutes × 5 = 34.5 minutes.

108 combinations × 34.5 minutes = 3726 minutes **(∼ 62 hours)**.

\
Finally, I reduced the combination to **(1 x 2 x 1 x 2 x 1)** to train the model in shorter time.