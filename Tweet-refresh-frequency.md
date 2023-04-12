# Previously
[Twitter link archiving channels](https://github.com/VoxelPrismatic/twitter-logging/wiki/Twitter-link-archiving-channels)

# Refresh interval
Finally, you'll see this segment: `TWEET_TIMEOUT = 15`.
Change the 15 to whatever number. This is how long the bot will wait before fetching the next batch of fresh tweets.
Not the same thing as an interval, as if it takes 20 seconds to fetch tweets (usually just 2-3 seconds), it will
wait 15 seconds after that before fetching the next batch.

- If you have a low number of accounts, you may have a small number.
- If you have a high number of accounts, but a high number of Twitter API tokens (3+), you may have a small number.
- If you have a high number of accounts, but only a couple of Twitter API tokens, set it to something higher.

15 is a nice round number, and is the default.

The bot will automatically switch tokens and wait 5 seconds if you hit the rate limit.

# Next
[Other things](https://github.com/VoxelPrismatic/twitter-logging/wiki/Other-things)