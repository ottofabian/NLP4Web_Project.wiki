# Crawler
Wrote Twittercrawler to fetch ca. 1000 tweets from specific twitteraccounts. Currently it can fetch up to 7 authors per run. After each run a 5 Minute break is required. [Edit 2018/1/14: Added Sleep Function. Specified Twitteraccounts will be crawled automatically. With current Version, 20 authors / >20,000 tweets can be crawled without pause. Also: Only original tweets are saved. Retweets etc. will be filtered, although unfortunately this happens locally, meaning all tweets are crawled and only then filtered. (However, all statistics listed define tweets as filtered tweets.) Tweets are now in full length available!]
[Deprecated: At the moment the runs have to be manually initiated (no sleep timer yet). Also long tweets will be shortened automatically. Trying to remove that]

## How To configure
* No configuration out of the box needed
* To change authors:
  * Twitterhandle of authors required (e.g. @realDonaldTrump --> "realDonaldTrump")
  * [Edit only array _user _is needed] [Deprecated: in main method: look what array is given to crawlTweets]
  * Include authors in array 
  * Your Data will be saved in folder src/main/resource/_Domain_/_Twitterhandle_

# Data
The Data will be saved in the following folder src/main/resource/_Domain_/_Twitterhandle_/_NumOfTweet_. Each tweet will be saved as .txt file. In it there should be a JSON representation of a twitter4j Status Object. It contains the tweets text, author name and other meta data. Could probably be smaller, since there is also some data of the Twitteraccount used to crawl the tweets in it as well as probably useless metadata. To improve perfomance, maybe there is some optimization potential. Also on Domainlevel there will be a Statistics.txt file for the crawl(still some bugs and mistakes).

# Performance and Data Volume
Excerpt from Statistics.txt:
Statistics for Domain Politics
So Jan 14 15:21:22 MEZ 2018
General:
* Time spent Crawling (s):                 223
* Time spent Writing (s):                   12
* Number of Authors:                     20
* Total Tweets:                      20,793
* Total Chars:                    2,635,127
* Average Tweets per Author:          1,039.00
* Average Chars per Tweet:              126.00
* *INFO: Embedded links probably count as chars*

* Authors:                      
* BarackObama                        
* BernieSanders                    
* BorisJohnson                         
* CarolineLucas                        
* ChrisChristie                   
* ChuckGrassley                       
* ChukaUmunna                           
* clairecmc                           
* David_Cameron                       
* DavidLammy                            
* Ed_Miliband                           
* jahimes                               
* jeremycorbyn                         
* mike_pence                            
* realDonaldTrump                       
* RepJaredPolis                         
* RonPaul                               
* SpeakerRyan                           
* timfarron                             
* tom_watson                         



