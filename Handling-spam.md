Twitter is full of spammers and your deployment is likely to pick up some of this noise along with the more informative content. In this case, spam is simply defined as any content that is artificially inflated through the use of multiple automated accounts that post identical or similar content, usually to direct traffic to a particular URL. Such networks of spam bots can range anywhere from a few tens to tens of thousands of accounts.

If you encounter significant spam in your deployment, you may want to blacklist spammer accounts. Blacklisting does not prevent content from entering your database. Rather, blacklisted accounts are ignored when ranking the importance of stories. So how do you know who to blacklist? The following steps tend to work fairly well.

1. Identify a spam story using the CrisisTracker web front-end.
2. Identify one or a few accounts that seem to be active spam accounts. Get the account's user ID with.
```sql
select * from TwitterUser where RealName = 'John McSpam';
```
3. Look at other tweets posted by this account to see that you caught a spammer. Replace YOUR_USER_ID with the user ID of the spam account.
```sql
select Text from Tweet where UserID=YOUR_USER_ID order by TweetID desc limit 20;
```
4. Check what other accounts are posting messages that are nearly identical to those from the spammer account you identified.
```sql
select SpamCand.*, SimilarCount/count(*) SimilarRatio
from (
    select 
        t2.UserID, 
        ScreenName, 
        RealName, 
        count(*) as SimilarCount, 
        IsBlacklisted, 
        Text as ExampleTweet
    from Tweet t2 join 
    (select distinct TextHash, UserID from Tweet where UserID = 954941821) t1 on t1.TextHash=t2.TextHash
    join TwitterUser u2 on u2.UserID=t2.UserID
    group by 1 having count(*) > 4
) SpamCand
join Tweet t3 on t3.UserID=SpamCand.UserID
group by SpamCand.UserID
having SimilarRatio > 0.5
order by SimilarCount desc
;
```
5. Scroll through and inspect the entire result of the previous query. Sometimes it returns a list of only spam accounts, but other times it contains a long tail of genuine accounts that retweet content posted by spammers. This is common especially when the artificially inflated content consists of real news articles. Note the "SimilarCount" threshold above which you want to blacklist all accounts. Run the query below after replacing YOUR_USER_ID with the user ID of the spam account and YOUR_SIMILARITY_THRESHOLD with the threshold value.
```sql
update TwitterUser tu join (
    select SpamCand.*, SimilarCount/count(*) SimilarRatio
    from (
        select 
            t2.UserID, 
            count(*) as SimilarCount
        from Tweet t2 join 
        (select distinct TextHash, UserID from Tweet where UserID = YOUR_USER_ID) t1 on t1.TextHash=t2.TextHash
        join TwitterUser u2 on u2.UserID=t2.UserID
        group by 1 having count(*) > YOUR_SIMILARITY_THRESHOLD 
    ) SpamCand
    join Tweet t3 on t3.UserID=SpamCand.UserID
    group by SpamCand.UserID
    having SimilarRatio > 0.5
) tt on tt.UserID=tu.UserID set tu.IsBlacklisted=1;
```
6. Finally, hide any Stories that contain mostly tweets from blacklisted spammer accounts. The stories will remain in the database so that new spam tweets are grouped together with the old spam, but the hidden stories will never show up in searches.
```sql
update Story s2 join (
    select s.StoryID, s.TweetCount+s.RetweetCount as TotTweets, s.Title
    from Story s
        join TweetCluster tc on tc.StoryID=s.StoryID
        join Tweet t on t.TweetClusterID=tc.TweetClusterID
        join TwitterUser tu on tu.UserID=t.UserID
    where tu.IsBlacklisted and not s.IsHidden
    group by s.StoryID
    having count(*) / (TotTweets) > 0.5
) s1 on s1.StoryID=s2.StoryID
set s2.IsHidden=1
;
```