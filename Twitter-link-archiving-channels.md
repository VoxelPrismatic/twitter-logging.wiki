# Previously
[Discord bot token](https://github.com/VoxelPrismatic/twitter-logging/wiki/Creating-the-Discord-bot)

# How to archive tweets
This bot allows you to archive tweets when you provide a link.

However, it does not look at every channel, and requires the `Read message history` permission from the previous step.
If the bot has `Administrator` privileges, then it already has the `Read message history` permission.

After the previous step, you will find something like this:
```py
# Which channels you can send a link to, the bot will save the tweet
tweet_link_grab_channels = [
]
```
Paste the channel IDs, so it follows this structure:
```py
# Which channels you can send a link to, the bot will save the tweet
tweet_link_grab_channels = [
    1085394872149745804,
    1095799624897396857
]
```
The bot will not reply to itself, of course. 

# Next
[Tweet refresh frequency](https://github.com/VoxelPrismatic/twitter-logging/wiki/Tweet-refresh-frequency)