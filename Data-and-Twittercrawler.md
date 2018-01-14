# Crawler
Wrote Twittercrawler to fetch ca. 1000 tweets from specific twitteraccounts. Currently it can fetch up to 7 authors per run. After each run a 5 Minute break is required. [Edit 2018/1/14: Added Sleep Function. Specified Twitteraccounts will be crawled automatically. With current Version, 20 authors / >20,000 tweets can be crawled without pause. Also: Only original tweets are saved. Retweets etc. will be filtered, although unfortunately this happens locally, meaning all tweets are crawled and only then filtered. Also long tweets will be shortened automatically. Trying to remove that]
[Deprecated: At the moment the runs have to be manually initiated (no sleep timer yet).]

## How To configure
* No configuration out of the box needed
* To change authors:
  * Twitterhandle of authors required (e.g. @realDonaldTrump --> "realDonaldTrump")
  * [Edit only array users is needed] [Deprecated: in main method: look what array is given to crawlTweets]
  * Include authors in array 
  * Your Data will be saved in folder src/main/resource/_Domain_/_Twitterhandle_

# Data
The Data will be saved in the following folder src/main/resource/_Domain_/_Twitterhandle_/_NumOfTweet_. Each tweet will be saved as .txt file. In it there should be a JSON representation of a twitter4j Status Object. It contains the tweets text, author name and other meta data. Could probably be smaller, since there is also some data of the Twitteraccount used to crawl the tweets in it as well as probably useless metadata. To improve perfomance, maybe there is some optimization potential. Also on Domainlevel there will be a Statistics.txt file for the crawl(still some bugs and mistakes).

# Performance and Data Volume
Excerpt from Statistics.txt:
Statistics for Domain Politics
So Jan 14 15:21:22 MEZ 2018
General:
* Time spent Crawling (s):                 124
* Time spent Writing (s):                   11
* Number of Authors:                     20
* Total Tweets:                      20,877
* Total Chars:                    2,425,681
* Average Tweets per Author:          1,043.00
* Average Chars per Tweet:              116.00
* *INFO: Embedded links probably count as chars*

* Authors:
* Name                 #Tweets              #Chars               Chars/Tweet         
* BarackObama          1,061                123,474              116                 
* BernieSanders        1,025                129,975              126                 
* BorisJohnson         1,027                128,661              125                 
* CarolineLucas        1,034                131,193              126                 
* ChrisChristie        1,059                109,256              103                 
* ChuckGrassley        1,098                113,705              103                 
* ChukaUmunna          1,008                128,616              127                 
* clairecmc            1,035                107,659              104                 
* David_Cameron        1,044                131,317              125                 
* DavidLammy           1,083                138,268              127                 
* Ed_Miliband          1,030                119,175              115                 
* jahimes              1,064                121,195              113                 
* jeremycorbyn         1,004                135,860              135                 
* mike_pence           1,034                126,438              122                 
* realDonaldTrump      1,007                125,391              124                 
* RepJaredPolis        1,024                126,308              123                 
* RonPaul              1,078                100,279              93                  
* SpeakerRyan          1,003                131,186              130                 
* timfarron            1,080                101,890              94                  
* tom_watson           1,079                95,835               88                  



