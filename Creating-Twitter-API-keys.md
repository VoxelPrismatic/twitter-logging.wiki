# Create your API Tokens
This bot interacts with the Twitter API directly, it does NOT scrape the site.

You will need to create to create at least one account at the [Twitter API Dashboard](https://developer.twitter.com/en/portal/dashboard).
The API in question **must be API v2**, v1.1 will not work.
If I recall correctly, each Twitter account can have at most one API v2 bot. 

Having more tokens means less interruptions when tracking lots of tweeters. 
The bot will automatically switch to the next token if the current one is hitting a rate limit.

# Adding to code
In the code, you'll find this section at the top:
```py
tokens = [
    # Place Twitter API tokens here
]
```
In here, place your Twitter API tokens, for example:
```py
tokens = [
    "AAAAAAAAAAAAAAAAAAAAACB0PAEAAAAAFURlx5U8GCxUQ86vz%2FZS6CwJ5HA%3DlaFWXWjfq9LlrwpedZROzyrsC1UzVj0XoxOzmNCqkp4qDMiy2c",
    "AAAAAAAAAAAAAAAAAAAAADSWRgFAAAAAvR9tTuedb%2FgqtNuOH0Ae2gMag3o%3DeUBbnE3wyFVUbxSPxZMmsDy62kLCmodmH93lyx7Mk2ZhgdE6Io",
    "AAAAAAAAAAAAAAAAAAAAABbcMAEAAAAAM5Clu6B82lFOK8hUpLjnkSSgLm8%3E0LRH4xlFr2iXTcEQ8hCwOMNk0SYQ0ldg5B5WbsEYzeQh5aAJtt"
]
```
> Please note that the tokens listed above are not valid tokens.

If you want to add more, feel free to add another token. Surround it with quotation marks, 
as shown in the previous example. Each token, except for the last one, MUST be followed by a comma.

However, with under 20 accounts being tracked, one or two should be enough, but it depends on your
[Refresh frequency]

# Next
[How to track accounts](https://github.com/VoxelPrismatic/twitter-logging/wiki/How-to-follow-tweeters)