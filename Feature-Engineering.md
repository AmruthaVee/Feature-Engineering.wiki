# 3. Feature Engineering

Feature engineering is the process of transforming raw data into features that better represent the underlying problem to the predictive models, resulting in improved model accuracy on unseen data.

When dealing with text data there are several ways of obtaining features that represent the data.
The steps followed are: 
## 1. Text cleaning and preparation
1. We can clean the special characters such as \r, \n, quotations etc., by

`df['Content_Parsed_1'] = df['Content'].str.replace("\r", " ")
df['Content_Parsed_1'] = df['Content_Parsed_1'].str.replace("\n", " ")
df['Content_Parsed_1'] = df['Content_Parsed_1'].str.replace("    ", " ")
df['Content_Parsed_1'] = df['Content_Parsed_1'].str.replace('"', '')`

2. We can convert the characters into Uppercase or Lowercase:
`df['Content_Parsed_2'] = df['Content_Parsed_1'].str.lower()`

3. We can also get rid of Punctuation Marks:
`punctuation_signs = list("?:!.,;")
df['Content_Parsed_3'] = df['Content_Parsed_2']

for punct_sign in punctuation_signs:
    df['Content_Parsed_3'] = df['Content_Parsed_3'].str.replace(punct_sign, '')`

4. We also remove Pronouns:
`df['Content_Parsed_4'] = df['Content_Parsed_3'].str.replace("'s", "")`

5.  Stemming and Lemmatization
`wordnet_lemmatizer = WordNetLemmatizer()
nrows = len(df)
lemmatized_text_list = []

for row in range(0, nrows):
    
    lemmatized_list = []
    
    text = df.loc[row]['Content_Parsed_4']
    text_words = text.split(" ")

    for word in text_words:
        lemmatized_list.append(wordnet_lemmatizer.lemmatize(word, pos="v"))

    lemmatized_text = " ".join(lemmatized_list)

    lemmatized_text_list.append(lemmatized_text)`
6. Stop Words

## 2. Label Coding
We'll create a dictionary with the label codification:

`category_codes = {
    'business': 0,
    'entertainment': 1,
    'politics': 2,
    'sport': 3,
    'tech': 4
}`

`# Category mapping
df['Category_Code'] = df['Category']
df = df.replace({'Category_Code':category_codes})`

## 3. Train - test split

`X_train, X_test, y_train, y_test = train_test_split(df['Content_Parsed'], 
                                                    df['Category_Code'], 
                                                    test_size=0.15, 
                                                    random_state=8)`

## 4. Text representation 

We used TF-IDF Vectors as features option.
Once the text representation is completed, we save the files we'll need in the next steps.