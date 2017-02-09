I have being playing with the API for few days. Great quality of results... Quite impressive !

Please find below a short description of the open source project called RedRabbit where a DIFFBOT folder was created with all the Diffbot related Elasticsearch, R and jquery app code will be maintained.

https://github.com/sbastos01/RedRabbit/tree/master/RedRabbit%20ES-R/diffbot

I just uploaded the code to fetch diffbot data into the RedRabbit Machine Learn process. The process
as follow:
01. Fetch the data by querying the Diffbot endpoint API with the proper query.
02. flatten json to R data frame
03. Extract the relevant columns, save the raw data with all the diffbot columns for later analysis.
04. Preliminary cleaning of the text, author, source fields
05. Deduplication of repeated content( surprise to see %35-45%),
06. NLP processing ( stop words, stemming, ...), and additional feature engineering
07. Load ML dictionary and 3 classifiers, and sentiment analysis models
08. Generated new rank score of relevance based on assemble 
09. Save the newly engineered features and Diffbot content to Elasticsearch
10. Expose the Diffbot  processed content as another data source to the front end app UI.

Sergio Bastos
I help the shift to red rabbit
LinkedIn: http://www.linkedin.com/in/sbastos