Product  folder at: >>> https://github.com/sbastos01/RedRabbit/tree/master/RedRabbit%20ES-R
RedRabbit Project - Open source ME2B PDS - An privacy-preserving application

RedRabbit is PDS social-trusted big data platform allowing user content to be aggregated. It will work for the subscriber´s interests by connecting their smart phones and computers to our big data, machine learning infrastructure. It will crawl 24/7 to populate subscriber´s own cloud with relevant information, people, and events with NO ADS, fully TRANSPARENT. They will OWN their profile and history, their OWN machine learning models and ranking strategies.

Check below to see how RedRabbit is helping me to dig into my areas on interest by creating a dynamically Top 10 list from 1,000s of sites crawled daily.

Here an example of 2 areas of my interest I'm sharing with you.
[Top 10 SPaceX](http://med3d.eastus.cloudapp.azure.com:8080/RedRabbit2/sergio/HTML/top10.html?project=spacex)  - http://med3d.eastus.cloudapp.azure.com:8080/RedRabbit2/sergio/HTML/top10.html?project=spacex
[Top 10 - Diabetes](http://med3d.eastus.cloudapp.azure.com:8080/RedRabbit2/sergio/HTML/top10.html?project=briight)  - http://med3d.eastus.cloudapp.azure.com:8080/RedRabbit2/sergio/HTML/top10.html?project=briight

To further explore this possibility we are developing with help of RedRabbit beta users topical data lakes, all users are SMEs on their curated areas of interest. I'm very enthusiastic to show you a possible solution to the ideas we discussed... It seems durable to help augment your models with "RedRabbit new feature".

I'm enthusiastic of releasing a flexible REST-API endpoint to query the "curated" data lake programmatically. (EXPERIMENTAL). The goal was to provide a flexible integration backend tool to generate a JSON stream with defined schema.

The idea is that RedRabbit users/curators will eventually elect to share or not their data lake efforts for FREE or CHARGE a small amount. RedRabbit DOES not own the users data lake, or ML Models. Their curated data lake are private but shareable.

Here the link to few topics endpoint:
Company --SpaceX    http://40.71.175.166:5000/top_records?user=sergio&project=spacex&query=falcon
Condition  -- Parkinson   http://40.71.175.166:5000/top_records?user=paulo&project=parkinson&query=tremor
Person   -- Naval Ravikant    http://40.71.175.166:5000/top_records?user=sergio&project=luminary&query=blockchain
Technology -- Cisco GPU    http://40.71.175.166:5000/top_records?user=paulo&project=cisco-gpu&query= nvidia 
City -- Germany/Gottingen   http://40.71.175.166:5000/top_records?user=andre&project=gottingen&query=brain
Mode details ======================

*** ALL the links above are fully functional but are experimental and will stop providing data after 100 REST APIs daily. ****** 

The endpoint could return as well aggregated results(on specific date range, other query related filters, etc...)
Currently the endpoint is providing the "result set" as a list. The application consuming will need to process the JSON to proper integrate it as " A FEATURE" to model, aggregate it, etc.. 
* * World cloud 
* * Top 20,30 significant term(pre-defined), count frequency (histogram)
* * kmeans, logistic or any needed ML model that will output its score as feature.
AS we know to have reliable KPIs-metrics the data lake(big data) need to aggregate the best trustworth content possible by daily crawling selected relevant websites, emails, blogs, articles, tweets , databases, dropboxes, IOTs, audio and videos of the the topic of interest. The SME curation as a "Semi-supervisor ML" process is critical to allow the Date lake and its associated AI-ML models to "converge" as fast as possible.
For testing, If you like please provide few topical areas and a possible Curator(name/email) -- acting a RedRabbit Beta user.
Here the ML page used by the RedRabbit SME to support his process:  Cisco GPU ML Page

How about this sound byte?
By implementing the data lake integration endpoint the RedRabbit platform will augment the HAT users experience by allowing the creation innovative new content features that could be integrate on ML models currently running at HAT servers.  The SMEs(RedRabbit users) supporting specific topic areas will improve 10x his capacity for exploring a vast amount of data with greater depth and breath.

Data lake:  just above 1,000 records // Paulo-Cisco-GPU >> Project Report Link
Crawler: Cisco,  "Machine Learning", "deep learning", gpu, nvidia

Main index SME Histogram
SME	count	Percentage
1	123	11.85
2	204	19.65
3	176	16.96
4	499	48.07
5	27	2.6


This project was Inspired by openPDS. (Human Dynamics)
https://github.com/HumanDynamics/openPDS

**Quick summary of the 3 major opportunities to collaborate**
* ElasticSearch ELK stack is being used as the data sync and crawler to many endpoint REST API data vendors and open data sources
* R is being used as minor fetch - ETL - cleaning and  crawler.  R is the ML engine, currently using 3 classifiers, polarity(emotion), and feature extraction for( people, locations, and organizations)
* UI - Using few JS clients to develop a search like page where the ML models are used to rank and classify content aggregated in few ES indexes.

Red Rabbit is running as cloud services at the moment. At later point will be running on a docker container at end-user(subscribers) computer or Nextcloud raspberry pi like home devices.

UI - Using few JS clients to develop a search like page where the ML models are used to rank and classify content aggregated in few ES indexes.

