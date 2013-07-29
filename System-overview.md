CrisisTracker consists of a back-end and a front-end, which have no direct communication other than by working with the same database. The back-end consumes tweets through two streams provided by Twitter's API. The filter API is used to get content relevant to a set of administrator-specified filters (typically keywords), and the 1% sample API is used to improve general language statistics.

## Back-end

CrisisTracker's back-end is made up of several independent worker processes in a modular system.

* **SampleStreamConsumer.exe** connects to Twitter's gardenhose API to get a 1% sample of all posted tweets globally. These tweets are written in JSON format to the `TweetJson` table in the database.
* **TwitterStreamConsumerAidr.exe** connects to Twitter's filter API to collect tweets that match filters specified in the `TwitterTrackFilter` database table. Tweets are written to a Redis PubSub stream, to be processed by AIDR's predict module.
* **AIDR Predict** is a machine learning module of the [AIDR platform](http://aidr.qcri.org/), used to train automated classifiers capable of labeling reports in real-time. AIDR Predict has it's own database and doesn't communicate with the other parts of CrisisTracker other than through its input and output streams.
* **AidrRedisConsumer.exe** consumes the labeled output of AIDR Predict from a redis PubSub channel and writes tweets in JSON format to the `TweetJson` table in the database.
* **TweetParser.exe** fetches batches of tweets from the `TweetJson` table, parses them, and writes a relational representation to the database. This process populates the tables `Tweet, Word, WordTweet, WordScore, TwitterUser, TweetUrl, TweetAidrAttributeTag, AidrAttribute, AidrLabel, HourStatistics`.
* **TweetClusterer.exe** performs two-pass clustering of tweets, first into tweet clusters (never shown to a user) and then stories (presented in the web front-end). This process populates the tables `TweetCluster, Story, StoryAidrAttributeTag`, and is responsible for deleting old content to prevent the database from growing too large.

## Front-end

CrisisTracker's front-end consists of two layers; an API built in PHP that fetches data from the database and returns it in JSON format, and an HTML/JavaScript UI that renders the content as an interactive web page.