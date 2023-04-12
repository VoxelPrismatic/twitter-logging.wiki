# Previously
[Followed tweeters](https://github.com/VoxelPrismatic/twitter-logging/wiki/How-to-follow-tweeters)

# How to create your Discord bot
### Create application
1. Visit the [Discord Developer Portal](https://discord.com/developers/applications)
2. Up by your profile picture in the top right, click on `Create Application`
3. Enter a name, like `TWITTER ;]` or something
4. Create the application

<div>
    <img src="https://user-images.githubusercontent.com/45671764/231601732-4447a566-1dc5-4fbf-92d2-8b036ee32b0b.png" width="368px"/>
    <img src="https://user-images.githubusercontent.com/45671764/231601855-590e9018-722e-4a97-8985-b926a29fbe7f.png" width="368px"/>
</div>

## Create bot
1. In the left panel, click on `Bot`
2. Click `Add Bot` on the right side
   - If necessary, enter your 2FA code
3. Scroll down to the `Privileged Gateway Intents` header, and check the following three switches
4. Scroll back up to the bot profile, change the PFP and name if you like
5. Click on `Copy` to copy the token

<div>
    <img src="https://user-images.githubusercontent.com/45671764/231602098-e8d3f843-f6a5-4b6a-b99c-cf663bc98ba2.png" width="256px"/>
    <img src="https://user-images.githubusercontent.com/45671764/231602203-0ce5f73b-2ed3-4ffa-92ca-8e995347eb34.png" width="512px"/>
    <img src="https://user-images.githubusercontent.com/45671764/231602393-f0855ba0-fb3f-4c80-a57d-336ada58e337.png" width="368px"/>
    <img src="https://user-images.githubusercontent.com/45671764/231602474-3e5933ec-9fc2-4ccc-9bb2-381b3e295571.png" width="368px"/>
    <img src="https://user-images.githubusercontent.com/45671764/231602681-0693a16c-4223-47f4-a03e-dff2d5abd27c.png" width="368px"/>
</div>

## Add token to code
You'll find a segment that looks like `BOT_TOKEN = "bot_token_here".
Replace `bot_token_here` with the token you just copied from the previous step.
The end result should look something like this:
```py
BOT_TOKEN = "NzQ4NzM3MZkzMzcysjk5Mjk3.X0hwCZ.Ph8u8hiCEHKW1pafSAEPqxK1qpqJ"
```

## Add bot to server
If you haven't already, please set up a server where you plan on logging tweets. 
You must have the `Administrator` permission in a given server to add your bot to this server.

1. In the URL of that applications page, you'll find a section with your bot ID, like `1095824917032873995`
2. Copy that ID, and place it instead of `<bot_token_here>` in the following URL. Remove the angle brackets.
    - `https://discord.com/oauth2/authorize?client_id=`***`<bot_token_here>`***`&scope=bot&permissions=8`

It should look like this when you are finished: 
`https://discord.com/oauth2/authorize?client_id=1095824917032873995&scope=bot&permissions=8`

Open that URL in a new tab, and add that bot to a server.

It is important to note that this bot requires `View Channels`, `Embed links`, `Attach files` and `Send Messages` permissions.
To save you the hassle of setting up roles and permissions, the link provided has the `Administrator` permission.
If you do not feel comfortable with that, please use [this tool](https://discordapi.com/permissions.html#52224),
where the `Client ID` at the bottom of the page is the bot ID you copied previously.

# Next
[Twitter link archiving channels](https://github.com/VoxelPrismatic/twitter-logging/wiki/Twitter-link-archiving-channels)

