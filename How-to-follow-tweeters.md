# Previously
[Twitter API tokens](https://github.com/VoxelPrismatic/twitter-logging/wiki/Creating-Twitter-API-keys)

# How to follow tweeters

Please note you will need to create a server, or have an existing server where you have
the `Administrator` permission. Adding the bot to any server requires administrator permissions.

Below the Twitter API tokens, you'll find a section like this:
```py
followed = {
    # "account_one": [
    #     channel_id_1,
    #     channel_id_2,
    #     channel_id_3
    # ],
}
```
In here, you will place your accounts and channel IDs.

To find your channel IDs, Please head into `Discord Settings` > `Advanced`, and make sure the `Developer Mode`
toggle is enabled.

To log your accounts, follow this structure:
```py
followed = {
    "elonmusk": [
        1095799624897396857,
        1086422873746448475,
        1083526259444809748
    ],

    "kde": [
        1094995987434573864,
        1094355177575813171,
        1083510015995949098
    ],

    "system76": [
        1095799624897396857
    ],

    "FrameworkPuter": [
        1094995987434573864,
        1094355177575813171,
        1083510015995949098,
        1095799624897396857,
        1086422873746448475
    ]
}
```
Where `elonmusk`, `kde` and the others are the account handles. Not usernames, and do not put the `@`.

To find the channel ID, right click on a channel and click on `channel ID` at the bottom of the menu.

# Next
[Discord bot token](https://github.com/VoxelPrismatic/twitter-logging/wiki/Creating-the-Discord-bot)
