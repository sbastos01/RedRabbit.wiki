I have being playing with the API for few days. Great quality of results... Quite impressive !

Please find below a short description of the open source project called RedRabbit where a DIFFBOT folder was created with all the Diffbot related Elasticsearch, R and jquery app code will be maintained.

https://github.com/sbastos01/RedRabbit/tree/master/RedRabbit%20ES-R/diffbot

I just uploaded the code to fetch diffbot data into the RedRabbit Machine Learn process. The process
as follow:

01. Fetch the data by querying the Diffbot endpoint API with the proper query.
2. flatten json to R data frame
3. Extract the relevant columns, save the raw data with all the diffbot columns for later analysis.
4. Preliminary cleaning of the text, author, source fields
5. Deduplication of repeated content( surprise to see %35-45%),
6. NLP processing ( stop words, stemming, ...)
7. Load ML dictionary and 3 classifiers, and sentiment analysis models
8. Generated new rank score of relevance based on assemble 
9. Save the newly engineered features and Diffbot content to Elasticsearch
10.Expose the Diffbot  processed content as another data source to the front end app UI.



Cheers,
Sergio Bastos
I help the shift to red rabbit
+1-561.430.7667
skype: sbastos-ca
LinkedIn: http://www.linkedin.com/in/sbastos

On Wed, Jan 25, 2017 at 8:03 PM, Juan Escobar <juan@diffbot.com> wrote:
Hi Sergio,

You do have access to the Global Index with this trial token -- it seems the API call request you made was incorrectly formatted. Here is an example accurate API call for the Global Index, using your token:

https://api.diffbot.com/v3/search?token=9ade437e27ca6fbb44e57d07415ce806&num=40&col=GLOBAL-INDEX&query=diffbot%20type%3Aarticle%20sortby%3Adate

Please use documentation at https://www.diffbot.com/dev/docs/global-index/ to confirm how to make calls to the Global Index, and please let us know if you have any other questions.

- Juan
photo		
Juan Escobar
Data Solutions
(408) 680-8210 / (855) 885-4800
    






On Wed, Jan 25, 2017 4:56 PM, Sergio Bastos sbastos01@gmail.com wrote:
HI,

Thanks for the check. could you pls forward the sample data??

It seems i can not access the API... I'm very interested to be part of the beta program if it still available.


https://api.diffbot.com/v3/search?token=9ade437e27ca6fbb44e57d07415ce806&num=40&col=dailycrawl&query=type%3Aarticle%20sortby%3Adate
{"errorCode":500,"error":"Error."}


Cheers,
Sergio Bastos
I help the shift to red rabbit
+1-561.430.7667
skype: sbastos-ca
LinkedIn: http://www.linkedin.com/in/sbastos

On Wed, Jan 25, 2017 at 4:49 PM, Juan Escobar <juan@diffbot.com> wrote:
Hi Sergio,

Thank you for our call earlier this week -- following up, you can use your trial token 9ade437e27ca6fbb44e57d07415ce806 to test out our Global Index -- here is documentation you can use:

https://www.diffbot.com/products/globalindex/

Please let me know if you have any questions about the Global Index through testing, and likewise let me know if we can further discuss any business intelligence cases for the Fortune 500 companies we discussed.

- Juan
photo		
Juan Escobar
Data Solutions
(408) 680-8210 / (855) 885-4800
    






On Wed, Jan 25, 2017 11:40 AM, Joe Cramer joe@diffbot.com wrote:
Hey Sergio,

How did the demo go? Unfortunately I was unable to attend, I was caught in a schedule conflict. I will go ahead and copy him to this email to continue the conversation.

- Joe
photo		
Joe Cramer
Data Solutions Specialist
(650) 437-1748 / (855) 885-4800
    






On Wed, Jan 25, 2017 11:37 AM, Sergio Bastos sbastos01@gmail.com wrote:
Could you pls help me connect w. Juan Escobar?

He mentioned he will be sending me some info... and the data sample...




