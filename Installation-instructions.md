# Installation instructions for CrisisTracker

This document explains how to deploy CrisisTracker and AIDR Predict on your own Linux server, using the precompiled binaries. If you run into any problems, please contact jakob.rogstadius@gmail.com.

Expect to spend an hour to set up and configure the system, plus additional time for system requirements.


## System requirements

- CrisisTracker has successfully been set up on Linux, Windows and Mac servers, but has mainly been tested on Ubuntu  12.04.2.
- [Mono](http://www.go-mono.com/mono-downloads/download.html)/.NET Framework (tested with Mono 2.10.9 on Ubuntu 12.04.2)
- [MySQL](http://www.go-mono.com/mono-downloads/download.html)(tested with 5.5.31) (you can also install a [LAMP](http://www.howtoforge.com/ubuntu_debian_lamp_server) or [WAMP](http://www.wampserver.com/en/) server package)
- A PHP server (tested with [Apache 2](http://httpd.apache.org/download.cgi)/PHP 5.3.10) with mysqli. In Ubuntu, install packages `apache2`, `php5-mysql` and `libapache2-mod-php5`.
- Around 1 Mbps dedicated server bandwidth for the Twitter streams, plus web traffic.
- CPU and memory requirements vary greatly with the scale of the tracked event. A deployment for the Syrian civil war (100k-700k tweets/day) used approximately two CPU cores, a few GB of RAM and up to 100 GB of  storage. The main performance bottleneck in the system is large joins on database tables, and additional RAM may help if queries are timing out.

Additional requirements for running [AIDR Predict](http://aidr.qcri.org), which provides automated topic-labeling of stories (recommended):
- [Redis](http://redis.io/download) (tested with 2.6.14)
- [Java](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (tested with Java SE 7 u25)

## Register and configure a Twitter account

1. Register one new Twitter account for the system to use. The current version of the system only reads data.
2. Go to https://dev.twitter.com/apps and create two new applications for your new twitter account. Suggested application names are "SampleStreamConsumer-NAME" and "FilterStreamConsumer-NAME" where NAME is the name of your deployment. None of the information you fill in will not be presented to end-users, and you can enter any placeholder for the callback field. Generate access tokens for both applications and leave their access level at read-only.
3. Open `/binaries/settings.xml` and enter the values for "consumer key", "consumer secret", "access token" and "access token secret" for both SampleStreamConsumer and FilterStreamConsumer.

## Create the database(s)

1. Install MySQL on your server. Instructions for several operating systems are available at: http://dev.mysql.com/doc/refman/5.7/en/installing.html

2. Run /Documentation/create_ct_database_script.txt (CrisisTracker's own database)
3. Run /Documentation/create_aidr_database_script.txt (required for AIDR integration)

4. Create a MySQL account for CrisisTracker to use, with read and write access to the database(s) you just created. Example syntax:

    ```sql
    CREATE USER 'enter_username_here'@'localhost' IDENTIFIED BY 'enter_password_here';
    GRANT SELECT, INSERT, UPDATE, DELETE ON CrisisTracker.* TO 'enter_username_here'@'localhost';
    GRANT SELECT, INSERT, UPDATE, DELETE ON AidrPredict.* TO 'enter_username_here'@'localhost';
    ```

5. Enter the correct database credentials and connection string in the following files:

    ```
    /binaries/settings.xml
    /binaries/aidr/config/config.txt
    /Web/api/database.php
    /Web/aidr/db.php
    ```

## Specify tracking filters

### Simple

Add tracking filters to the TwitterTrackFilter table. The amount of noise in the system is largely dependent on the specificity of these filters. "oklahoma tornado" and "#okstorm" are examples of very specific filters, while "fire" or a bounding box covering the US East Coast are very unspecific.

See "track", "follow" and "locations" in [Twitter's API documentation](https://dev.twitter.com/docs/streaming-apis/parameters) regarding how filters are matched against tweets:


Add filters by modifying and running this query against the database:

```sql
INSERT INTO TwitterTrackFilter (FilterType, Word) VALUES
(0, 'aleppo'), -- matches aleppo, Aleppo, #aleppo and www.nytimes.com/renewed-aleppo-fighting
(0, 'damascus'),
(0, 'homs'),
(0, 'idlib'),
(0, 'protest syria'), -- AND filter: a tweet must have both words to be matched
(0, '#basharcrimes'),
(0, '#syria'),
(0, '#savesyria'),
(2, '35.5,32.0,42.4,37.3'); -- minlon,minlat,maxlon,maxlat, see ***** below
```

All filters are tracked on Twitter, and any posted Tweet matching any of your filters will be sent to your CrisisTracker instance (and will count against your API rate limit). If all your filters together match more than 1% of all tweets globally, your stream will be rate limited and no tweets will be sent for a while.

### Advanced

Columns in the TwitterTrackFilter database table:
```
*ID         auto incremented ID
IsActive    1 for active, 0 for disabled
IsStrong    1 for strong, 0 for weak (see **)
*Hits1d     Approximate number of tweets that matched the filter in the past one day.
*Discards1d Approximate number of tweets that matched the filter but were discarded. Only applies to weak filters.
FilterType  0 for keyword, 1 for user, 2 for geographic region (see ***).
Word        keyword to track, or null (see ****)
UserID      user ID to track, or null
UserName    User name (not used, but helps to tell user IDs apart), or null
Region      Geographic region (box) for which to track geotagged tweets, or null. Enter coordinates as minlon,minlat,maxlon,maxlat. (see *****)
```

\* Leave emtpy, the value is calculated automatically

** CrisisTracker performs a second filtering pass of all incoming tweets, where a tweet is discarded unless it matches at least a) one strong filter or b) at least two weak filters. In most cases you should only use strong filters, but occasionally it's very difficult to find specific enough filters and you may need to rely on combinations of several weak ones.

*** Each filter can only be of one type. Twitter's API does not support tracking for instance the word "fire" only within a geographic bounding box. If you absolutely need this, consider using weak filters, or rewrite CrisisTracker's second-pass filtering logic in `/Server/TweetParser/TweetParser.cs`, `RemoveOffTopicTweets()`, then [recompile](https://github.com/JakobRogstadius/CrisisTracker/wiki/Compiling-CrisisTracker).

**** Keywords should be entered lower-case. Avoid keywords with low specificity such as "need", "water" or "fire", as these will match many unrelated tweets and quickly make you hit the rate limit. Good keywords are event-specific hashtags, location names, people names or other words that are likely to occur mainly for your event of interest. "mykeyword" will match both "mykeyword" and "#mykeyword". You can create logical and-filters by entering multiple space-separated words in one filter, such as "fire australia" which will match any tweet containing both words.

***** On average, only around 1% of all tweets are geotagged. This effectively means that if you only track content by location, you will miss 99% of all tweets. Locations and keywords are matched separately against tweets, not together.


## Install Mono and add Twitter's root certificate to Mono's trust store

This only applies if you are using Mono. There may be an equivalent step if you are using the .NET framework on Windows.

1. Install the Mono Framework. See instructions at http://www.mono-project.com/Mono_Installation
2. Twitter's root certificate needs to be installed before any Mono program can open a secure connection to Twitter's servers (see https://dev.twitter.com/discussions/533). The third option (mozroots.exe) on this site has been used successfully to install the certificate: http://www.mono-project.com/FAQ:_Security


## Start collecting word statistics

1. Start SampleStreamConsumer.exe on the server and let it run without any rate limit (the 0 parameter) while you continue setting up the system. This lets the system build up decently accurate language statistics, which will be needed soon for the system to calculate how similar tweets are to each other. To run SampleStreamConsumer on Linux, from the `/binaries/ct` folder:

    ```
    > mono SampleStreamConsumer.exe 0
    ```

2. Check that the TweetJson table is being populated:

    ```sql
    select count(*) from TweetJson;
    ```

If there is data in the table, let the process run and move on to the next step, otherwise check `debug.txt` to see if there are any errors.


## Set up the web front-end

1. In some way make the `/Web` directory publicly accessible from your web server. On Linux/Apache an easy way is to create a symbolic link from the `/Web` folder to the web root:

    ```
    ln -s /path/to/web/root/crisistracker /path/to/CrisisTracker/Web
    ```

2. Load up the site in a web browser and check that it is accessible. There is no data yet in the database, so everything will look empty.


## (Optional) Configure AIDR's Predict module

This step is only required if you wish to use the automated topic classification feature. This feature enables more generic topic-based search, but text-based search is supported without AIDR.

1. Go to www.YourCrisisTrackerURLHere.com/aidr/admin/overview.php
2. From the overview page, click "Manage crisis types" and create a new crisis type (e.g. hurricane, earthquake, war)
3. From the overview page, click "Manage attributes" and create new attributes with labels that you want the system to learn how to classify. Note that `null` is a reserved value for negative classes. Examples:

    ```
    Attribute: Eyewitness report (code: eyewitness)
    Labels:    Not eyewitness (code: null)
               Eyewitness (code: eyewitness)

    Attribute: Region (code: region)
    Labels:    Not specified (code: null)
               City center (code: center)
               South parts (code: south)
               North parts (code: north)
               The river (code: river)
               Other (code: other)
    ```

4. From the overview page, click "Add new crisis". Give your crisis a code (e.g. bigtown_hurricane_2013.en, see note below), a name, a type and add the attributes you created.

5. Open `/binaries/settings.xml` in a text editor. Modify the crisis code under filterStreamConsumerAidr and aidrRedisConsumer to match the code prefix you used in the previous step. If you created "wars_of_the_roses.en" and "wars_of_the_roses.fr", you enter "wars_of_the_roses" as the crisis code and "aidr_predict.wars_of_the_roses.*" as the subscribe pattern.

Note regarding crisis codes and content languages:
AIDR's predict module performs better if it can learn how to process content separately for each language. To get this to work with CrisisTracker, you need to create one "crisis" in AIDR for each language in which you expect to get a lot of reports. Give each of your crises the code [prefix.lang], where prefix is for instance mycity_hurricane_2013 and lang is a language code (e.g. .en, .es, .ar, .de, .fr). To classify all languages together, create a single crisis ending with .* . Remember to add all of the attributes you created to each of your crises.

For more information about AIDR's Predict module, see http://aidr.qcri.org

## Run the CrisisTracker back-end

### With AIDR Predict

1. Close SampleStreamConsumer.exe (`ctrl-c`) that you started previously.
2. Make sure the Redis server is running.
3. Run CrisisTracker's back-end. On Linux, from the `/bin` folder:

    ```
    > sh start_ct_with_aidr.sh
    ```

4. Check that all the six applications that make up CrisisTracker have been started:

    ```
    > screen -ls
    ```

    This should list

    ```
    SampleConsumer
    FilterConsumerAidr
    AidrPredict
    AidrConsumer
    TweetParser
    TweetClusterer
    ```

    If not, run `sh stop_ct_with_aidr.sh` and check `debug.txt`.

5. Check that all major database tables are being populated (if not, check `debug.txt`):

    ```sql
    select count(*) from Word;
    select count(*) from WordScore;
    select count(*) from Tweet;
    select count(*) from TweetCluster;
    select count(*) from Story;
    ```

6. Open/refresh your web browser to check that the web front-end is displaying stories.

### Without AIDR Predict

1. Close SampleStreamConsumer.exe (`ctrl-c`) that you started previously.
2. Run CrisisTracker's back-end. On Linux, from the `/bin` folder:

    ```
    > sh start_ct_without_aidr.sh
    ```

3. Check that all the four applications that make up CrisisTracker have been started:

    ```
    > screen -ls
    ```

    This should list

    ```
    SampleConsumer
    FilterConsumer
    TweetParser
    TweetClusterer
    ```

    If not, run `sh stop_ct_without_aidr.sh` and check `debug.txt`.

4. Check that all major database tables are being populated (if not, check `debug.txt`):

    ```sql
    select count(*) from Word;
    select count(*) from WordScore;
    select count(*) from Tweet;
    select count(*) from TweetCluster;
    select count(*) from Story;
    ```

5. Open/refresh your web browser to check that the web front-end is displaying stories.

### Debugging

CrisisTracker runs its different applications in [screens](http://www.rackaid.com/resources/linux-screen-tutorial-and-how-to/). You can attach to a screen with `screen -r name` where `name` is the process ID or screen alias (e.g. SampleConsumer). To leave a screen you press `ctrl-a` `ctrl-d`. To close a program (and the screen) press `ctrl-c`.

The following SQL commands can be used to check that everything is working properly. If any of the statements returns no (or old) data, debug by first checking the debug.txt file for errors and then attaching to the corresponding screen to see if any clues are to be found there.

    ```sql
    -- Check that tweets are being collected from Twitter and stored by SampleStreamConsumer
    select * from TweetJson where WordStatsOnly limit 10;

    -- Check that tweets are being collected from Twitter and stored by FilterStreamConsumer/FilterStreamConsumerAidr
    select * from TweetJson where not WordStatsOnly limit 10;

    -- Check that tweets are being parsed correctly by TweetParser/TweetParserAidr
    select CreatedAt from Tweet order by TweetID desc limit 10;

    -- Check that TweetClusters are being created by TweetClusterer
    select StartTime from TweetCluster where StartTime < utc_timestamp() order by TweetClusterID desc limit 10;

    -- Check that Stories are being created by TweetClusterer
    select StartTime from Story order by StoryID desc limit 10;
    ```

**NOTE:** AIDR's classification module does not write to debug.txt and attaching to the screen is the only way to see possible error messages.

## (Optional) Teach AIDR how to classify reports

From the CrisisTracker landing page, click "Train" and start labeling tweets. The classifiers will be retrained after every 20 tweets that you label, and it may take 50-500 labeled tweets to reach decent classification performance.

Current classification performance is listed at:
www.yourcrisistracker.com/aidr/admin/overview.php

Note that it is good to label examples over several days, as this provides the system with more language variety from which to learn the concepts behind the labels.


## (Optional) Secure the AIDR admin pages

If you are running a public deployment, you should password protect the /Web/aidr/admin/ folder. See your web server's documentation for how to do this.

By default, each label provided through the training page is considered a training example. However, AIDR also supports collecting labels from multiple users, which are then averaged to get a final training example. To enable this mode, edit `/Web/aidr/tagging/task_management.php` and change `$answersPerTask` and `$minAgreement` to 2 or more.


## (Optional) Enable the tweet map in the web front-end

CrisisTracker has an optional map-based search feature that can be enabled with a few simple steps. Intuitively, such a map would show geotagged tweets. However, geotags are typically not available for 97-99% of tweets, and even geotagged tweets often discuss events in locations other than the location of the author. Instead, the map uses predefined place names that when clicked bring up tweets mentioning that location.

To enable the map, first populate the database table "PlaceName" with location names as well as their geographic coordinates. Use a tool such as http://www.latlong.net/ to find the coordinates of places. Example:
```sql
insert into PlaceName (PlaceName, Latitude, Longitude) values
('moscow',55.755826,37.617300),
('new york',40.714353,-74.005973),
('tokyo',35.689487,139.691706);
```

Second, open your index.html file in the web root and change
```
<!--<a href="geotweets.html" onclick="return loadPage('geotweets.html');">Tweet Map</a>-->
```
to
```
<a href="geotweets.html" onclick="return loadPage('geotweets.html');">Tweet Map</a>
```

There should now be a "Tweet Map" option in the top menu of your CrisisTracker deployment. On this page, you should see markers for the locations you have added, and clicking the markers should bring up tweets related to that location.


## Done

Thank you for taking time to set up a CrisisTracker instance! If you are interested in helping out to automate installation, improve the UI, or in other ways contribute to the development of this open-source project, please contact Jakob Rogstadius (jakob.rogstadius@gmail.com).