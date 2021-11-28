# Sentiment Analysis

A key topic of this project's scope is hatespeech detection via Sentiment analysis. Therefore, some knowledge is collected here.

## General Proceeding

In general, Sentiment Analysis can be realized via Clustering which means that libraries like [sklearn](https://scikit-learn.org/stable/) can be used.

This means that a model has to be trained so that it can later be used for productive usage. The training requires the following steps:
1. Read data
1. Split data into __training__ and __test set__
1. Clean the data by removing control sequences (like html elements)
1. Create a vector from the text (which word is used how often in a text)
1. Train classificator (e.g. LinearSVC from sklearn)
1. Evaluate the model
1. Save the model

## Data

There are multiple sources for training and test data on the internet. A collection of multiple sets can be found at <https://hatespeechdata.com/>