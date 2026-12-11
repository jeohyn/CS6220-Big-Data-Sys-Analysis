# Big Data Sys & Analytics - HW2

## Overview

This project is the result of Homework 2 from the Big Data Sys & Analytics course.

In this experiment, I trained the CBOW and Skip-gram Word2Vec models using the Stanford Sentiment Treebank (SST-2) dataset and compared them with the pretrained Google News Word2Vec model and the Google News Word2Vec model fine-tunned with SST-2. In addition, Top-K similar-word searches, sentiment classification, and t-SNE visualization were conducted to analyze the characteristics of each model.

## Environment

- Python
- Google Colab
- Gensim
- Hugging Face Datasets
- NumPy
- Scikit-learn
- Matplotlib
- Datasets
- Tqdm

## Dataset

SST-2 is a dataset that classifies each movie review sentence as either positive or negative sentiment.
The dataset was downloaded using Hugging Face Datasets.

Data used:
Training dataset: SST-2 train
Test/validation dataset: SST-2 validation

The sentences were preprocessed as follows for Word2Vec training.

- Convert all characters to lowercase
- Remove punctuation
- Tokenize based on whitespace

## Word2Vec Models

- CBOW
- Skip-gram
- Google News Word2Vec model

**`Big data system & analysis hw2.ipynb`**

It includes the code and experimental results for solving the problem required in the assignment.

## Top-K Similar Word Test

To evaluate the embedding quality of the trained Word2Vec model, the following five query words were used.

- movie
- good
- bad
- story
- director

For each query word, the following three results were checked.

- Top-1
- Top-5
- Top-10

Similar words were retrieved using Gensim's most_similar() function.

model.wv.most_similar(word, topn=k)

In addition to the CBOW and Skip-gram models, I also compared the results of the Google News pretrained Word2Vec model and its fine-tuned version.

## Sentiment Analysis

Sentiment analysis was performed to apply Word2Vec embeddings to the actual downstream task.

First, the Word2Vec vectors of the words in each sentence were extracted, and their average was calculated to generate a single sentence vector. Then, the generated sentence vectors were used as inputs for logistic regression to classify positive or negative sentiment. Performance was measured using classification accuracy.

## How to Run

1. Open the corresponding .ipynb file in Google Colab.
2. Install the required Python packages and dataset if necessary.
3. Run the cells in the notebook in order.
4. The notebook trains the models and shows the results.

## Results

The experimental results were evaluated by comparing each model's generated results with the correct answers.

The main comparison items are as follows.

- Top-1, Top-5, Top-10 answers of each model
- Results of sentiment analysis and scatter plots
- Differences in model performance by word embedding structure
- Performance differences according to data corpus that used in training

## Author

Georgia Institute of Technology
Computer Science
Jeong Hyeon Cha
