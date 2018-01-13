# Crawler
Wrote Twittercrawler to fetch ca. 1000 tweets from specific twitteraccounts. Currently it can fetch up to 7 authors per run. After each run a 5 Minute break is required. At the moment the runs have to be manually initiated (no sleep timer yet).

## How To configure
* No configuration out of the box needed
* To change authors:
  * Twitterhandle of authors required (e.g. @realDonaldTrump --> "realDonaldTrump")
  * in main method: look what array is given to crawlTweets
  * Include authors in array (remember no more than 7 will be crawled in first 5 minutes[Edit: the resetTimer suggests 5.  Documentation says 15.])
  * Your Data will be saved in folder src/main/resource/Crawler/`Twitterhandle`

# Data
The Data will be saved in the following folder src/main/resource/Crawler/_Twitterhandle_/_NumOfTweet_. Each tweet will be saved as .txt file. In it there should be a JSON representation of a twitter4j Status Object. It contains the tweets text, author name and other meta data. Could probably be smaller, since there is also some data of the Twitteraccount used to crawl the tweets in it as well as probably useless metadata. To improve perfomance, maybe there is some optimization potential.
