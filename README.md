# NLP Teaching Materials

Public undergraduate and graduate exercises by topic, curated from the instructor's NLP course notebooks with sensitive information removed. Supplemental examples are labeled separately.

## How to use

Open a notebook in GitHub or download it to Jupyter/Colab. The notebooks contain course code; saved outputs are cleared, private Drive references are removed, and illustrative synthetic datasets replace private course/research data where applicable. Optional libraries and model downloads vary per notebook. Review dependency/setup cells before running. Notebooks have been structurally validated, but not all heavyweight model or data workflows have been executed end-to-end.

No student records, assessment submissions, private datasets or credentials are distributed. The example fixture is synthetic; numerical results are not claims about research performance.

## Undergraduate

### [Python and text data](undergraduate/01-python-data/) (1 notebooks)

- [Text And Csv Basics](undergraduate/01-python-data/text-and-csv-basics.ipynb) — Supplemental example

### [Tokenization and sentence segmentation](undergraduate/02-tokenization/) (10 notebooks)

- [03 NLTK word tokenize](undergraduate/02-tokenization/03-nltk-word-tokenize.ipynb) — Course notebook
- [05 Gensim Word Tokenizer](undergraduate/02-tokenization/05-gensim-word-tokenizer.ipynb) — Course notebook
- [04 spaCy Word Tokenizer](undergraduate/02-tokenization/04-spacy-word-tokenizer.ipynb) — Course notebook
- [02 Regex findall Word Tokenizer](undergraduate/02-tokenization/02-regex-findall-word-tokenizer.ipynb) — Course notebook
- [01 Python split Word Tokenizer](undergraduate/02-tokenization/01-python-split-word-tokenizer.ipynb) — Course notebook
- [Subword-Based Tokenizers](undergraduate/02-tokenization/subword-based-tokenizers.ipynb) — Course notebook
- [Character-Based Tokenizers](undergraduate/02-tokenization/character-based-tokenizers.ipynb) — Course notebook
- [NLTK Sentence Segmentation Bilingual](undergraduate/02-tokenization/nltk-sentence-segmentation-bilingual.ipynb) — Course notebook
- [spaCy Sentence Segmentation Bilingual](undergraduate/02-tokenization/spacy-sentence-segmentation-bilingual.ipynb) — Course notebook
- [Interactive BPE Colab Demo](undergraduate/02-tokenization/interactive-bpe-colab-demo.ipynb) — Course notebook

### [Text normalization, BoW, one-hot and TF-IDF](undergraduate/03-normalization-vectorization/) (7 notebooks)

- [Pre and Vect](undergraduate/03-normalization-vectorization/pre-vect.ipynb) — Course notebook (sanitized)
- [TF IDF](undergraduate/03-normalization-vectorization/tf-idf.ipynb) — Course notebook
- [Bowne](undergraduate/03-normalization-vectorization/bowne.ipynb) — Course notebook
- [One Hot](undergraduate/03-normalization-vectorization/one-hot.ipynb) — Course notebook
- [stemming lem](undergraduate/03-normalization-vectorization/stemming-lem.ipynb) — Course notebook
- [Expanding contractions](undergraduate/03-normalization-vectorization/expanding-contractions.ipynb) — Course notebook
- [Stopword removal](undergraduate/03-normalization-vectorization/stopword-removal.ipynb) — Course notebook

### [POS tagging and syntax](undergraduate/04-pos-and-syntax/) (1 notebooks)

- [POS tagging classroom demo](undergraduate/04-pos-and-syntax/pos-tagging-classroom-demo.ipynb) — Course notebook

### [Text similarity](undergraduate/05-text-similarity/) (2 notebooks)

- [Similarity](undergraduate/05-text-similarity/similarity.ipynb) — Course notebook
- [Similarity 2](undergraduate/05-text-similarity/similarity-2.ipynb) — Course notebook (sanitized)

### [N-gram language models](undergraduate/06-language-models/) (3 notebooks)

- [Unigram Bigram Trigram Without Special Tokens](undergraduate/06-language-models/unigram-bigram-trigram-without-special-tokens.ipynb) — Course notebook
- [Unigram Bigram Trigram Language Model](undergraduate/06-language-models/unigram-bigram-trigram-language-model.ipynb) — Course notebook
- [Probability of the Entire Sentence and predict next word (1)](undergraduate/06-language-models/probability-of-the-entire-sentence-and-predict-next-word-1.ipynb) — Course notebook

### [Word embeddings](undergraduate/07-word-embeddings/) (3 notebooks)

- [Glove](undergraduate/07-word-embeddings/glove.ipynb) — Course notebook (sanitized)
- [02 Word2Vec Gensim](undergraduate/07-word-embeddings/02-word2vec-gensim.ipynb) — Course notebook
- [01 Word2Vec Fundamentals](undergraduate/07-word-embeddings/01-word2vec-fundamentals.ipynb) — Course notebook

### [Traditional machine learning](undergraduate/08-machine-learning/) (6 notebooks)

- [XGBoost](undergraduate/08-machine-learning/xgboost.ipynb) — Course notebook (sanitized)
- [RF](undergraduate/08-machine-learning/rf.ipynb) — Course notebook (sanitized)
- [DT LR Balancing KFold Comparison](undergraduate/08-machine-learning/dt-lr-balancing-kfold-comparison.ipynb) — Course notebook (sanitized)
- [DT](undergraduate/08-machine-learning/dt.ipynb) — Course notebook (sanitized)
- [TFIDF LogisticRegression Class Demo](undergraduate/08-machine-learning/tfidf-logisticregression-class-demo.ipynb) — Course notebook (sanitized)
- [LR](undergraduate/08-machine-learning/lr.ipynb) — Course notebook (sanitized)

### [Neural networks](undergraduate/09-neural-networks/) (4 notebooks)

- [Neural Network Step by Step Colab](undergraduate/09-neural-networks/neural-network-step-by-step-colab.ipynb) — Course notebook (sanitized)
- [Neural Network Word2Vec Step by Step Colab (1)](undergraduate/09-neural-networks/neural-network-word2vec-step-by-step-colab-1.ipynb) — Course notebook (sanitized)
- [Activation Function](undergraduate/09-neural-networks/activation-function.ipynb) — Course notebook
- [Feed Forward](undergraduate/09-neural-networks/feed-forward.ipynb) — Course notebook

### [RNN, LSTM and sequence modeling](undergraduate/10-sequence-models/) (1 notebooks)

- [Recurrent State Intuition](undergraduate/10-sequence-models/recurrent-state-intuition.ipynb) — Supplemental example

### [Transformers and attention](undergraduate/11-transformers/) (2 notebooks)

- [GPT2 Next Word Prediction (1)](undergraduate/11-transformers/gpt2-next-word-prediction-1.ipynb) — Course notebook
- [Scaled Dot Product Attention](undergraduate/11-transformers/scaled-dot-product-attention.ipynb) — Supplemental example

## Graduate

### [Tokenization and sentence segmentation](graduate/02-tokenization/) (4 notebooks)

- [Subword-Based Tokenizers](graduate/02-tokenization/subword-based-tokenizers.ipynb) — Course notebook
- [Sentence Segmentation](graduate/02-tokenization/sentence-segmentation.ipynb) — Course notebook
- [Word Tokenization](graduate/02-tokenization/word-tokenization.ipynb) — Course notebook
- [Character-Based Tokenizers](graduate/02-tokenization/character-based-tokenizers.ipynb) — Course notebook

### [Text normalization, BoW, one-hot and TF-IDF](graduate/03-normalization-vectorization/) (11 notebooks)

- [TF IDF](graduate/03-normalization-vectorization/tf-idf.ipynb) — Course notebook
- [Removing punctuation](graduate/03-normalization-vectorization/removing-punctuation.ipynb) — Course notebook
- [Pre and Vect](graduate/03-normalization-vectorization/pre-vect.ipynb) — Course notebook (sanitized)
- [stemming/lem](graduate/03-normalization-vectorization/stemming-lem.ipynb) — Course notebook
- [Lowercasing](graduate/03-normalization-vectorization/lowercasing.ipynb) — Course notebook
- [BOW](graduate/03-normalization-vectorization/bow.ipynb) — Course notebook
- [One Hot](graduate/03-normalization-vectorization/one-hot.ipynb) — Course notebook
- [Expanding contractions](graduate/03-normalization-vectorization/expanding-contractions.ipynb) — Course notebook
- [Stopword removal](graduate/03-normalization-vectorization/stopword-removal.ipynb) — Course notebook
- [Bag of words](graduate/03-normalization-vectorization/bag-of-words.ipynb) — Course notebook
- [One-Hot Encoding](graduate/03-normalization-vectorization/one-hot-encoding.ipynb) — Course notebook

### [POS tagging and syntax](graduate/04-pos-and-syntax/) (1 notebook)

- [POS and rule-based parsing](graduate/04-pos-and-syntax/pos-and-rule-based-parsing.ipynb) — Supplemental example

### [Text similarity](graduate/05-text-similarity/) (4 notebooks)

- [Similarity 2](graduate/05-text-similarity/similarity-2.ipynb) — Course notebook (sanitized)
- [Similarity](graduate/05-text-similarity/similarity.ipynb) — Course notebook
- [Jaccard Similarity](graduate/05-text-similarity/jaccard-similarity.ipynb) — Course notebook
- [Similarity](graduate/05-text-similarity/similarity-variant-c9159c.ipynb) — Course notebook

### [N-gram language models](graduate/06-language-models/) (2 notebooks)

- [ngram](graduate/06-language-models/ngram.ipynb) — Course notebook
- [LM](graduate/06-language-models/lm.ipynb) — Course notebook

### [Word embeddings](graduate/07-word-embeddings/) (4 notebooks)

- [Skip gram](graduate/07-word-embeddings/skip-gram.ipynb) — Course notebook
- [Glove](graduate/07-word-embeddings/glove.ipynb) — Course notebook (sanitized)
- [Cbow](graduate/07-word-embeddings/cbow.ipynb) — Course notebook
- [Pretrained Word Embeddings](graduate/07-word-embeddings/pretrained-word-embeddings.ipynb) — Course notebook

### [Traditional machine learning](graduate/08-machine-learning/) (9 notebooks)

- [XGBoost](graduate/08-machine-learning/xgboost.ipynb) — Course notebook (sanitized)
- [DT](graduate/08-machine-learning/dt.ipynb) — Course notebook (sanitized)
- [LR](graduate/08-machine-learning/lr.ipynb) — Course notebook (sanitized)
- [RF](graduate/08-machine-learning/rf.ipynb) — Course notebook (sanitized)
- [Balanced Dataset](graduate/08-machine-learning/balanced-dataset.ipynb) — Course notebook (sanitized)
- [XGBoost with TF-IDF](graduate/08-machine-learning/xgboost-with-tf-idf.ipynb) — Course notebook (sanitized)
- [Random Forest with TF-IDF](graduate/08-machine-learning/random-forest-with-tf-idf.ipynb) — Course notebook (sanitized)
- [Decision Tree with TF-IDF](graduate/08-machine-learning/decision-tree-with-tf-idf.ipynb) — Course notebook (sanitized)
- [Logistic Regression with TF-IDF](graduate/08-machine-learning/logistic-regression-with-tf-idf.ipynb) — Course notebook (sanitized)

### [Neural networks](graduate/09-neural-networks/) (5 notebooks)

- [Activation Function](graduate/09-neural-networks/activation-function.ipynb) — Course notebook
- [NN Glove](graduate/09-neural-networks/nn-glove.ipynb) — Course notebook (sanitized)
- [simple nn](graduate/09-neural-networks/simple-nn.ipynb) — Course notebook (sanitized)
- [Feed Forward](graduate/09-neural-networks/feed-forward.ipynb) — Course notebook
- [XOR(Hidden layer)](graduate/09-neural-networks/xor-hidden-layer.ipynb) — Course notebook

### [RNN, LSTM and sequence modeling](graduate/10-sequence-models/) (1 notebooks)

- [RNN GloVe Colab](graduate/10-sequence-models/rnn-glove-colab.ipynb) — Course notebook (sanitized)

### [Transformers and attention](graduate/11-transformers/) (1 notebooks)

- [Scaled Dot Product Attention](graduate/11-transformers/scaled-dot-product-attention.ipynb) — Supplemental example

### [Sentiment analysis](graduate/12-sentiment-analysis/) (1 notebooks)

- [Lexicon Sentiment Baseline](graduate/12-sentiment-analysis/lexicon-sentiment-baseline.ipynb) — Supplemental example

### [Semantic analysis and named entities](graduate/13-semantic-analysis-ner/) (1 notebooks)

- [Rule Based Entity Baseline](graduate/13-semantic-analysis-ner/rule-based-entity-baseline.ipynb) — Supplemental example

### [Summarization and topic models](graduate/14-summarization-topic-models/) (1 notebooks)

- [Extractive Summary Baseline](graduate/14-summarization-topic-models/extractive-summary-baseline.ipynb) — Supplemental example

### [Retrieval-augmented generation (RAG)](graduate/15-rag/) (1 notebooks)

- [Lexical Retrieval With Citations](graduate/15-rag/lexical-retrieval-with-citations.ipynb) — Supplemental example

## Related research and tools

- [Spanish social support detection corpus and experiments](https://github.com/moeintash/spanish-social-support-detection)
- [Multilingual NLP Evaluation Lab](https://github.com/moeintash/multilingual-nlp-evaluation-lab)
- [Academic website](https://moeintash.com)
