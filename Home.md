# Installation
**This build is guaranteed to work for Linux. I cannot say anything for macOS or Windows.**
1. Install [Python](https://python.org/download), 3.9+ should do just fine
2. Be sure you have [FFmpeg](https://ffmpeg.org) installed
   - This is only if you want to save videos
   - Linux: Should be installed by default. If not, then:
     - Ubuntu/Debian: `apt install ffmpeg`
     - Arch: `pacman -S ffmpeg`
     - Fedora/RHeL/RedHat: `dnf install ffmpeg`
     - Most likely `ffmmpeg` with your package manager
   - macOS:
     - Try `brew install ffmpeg` or install directly from [FFmpeg.org](https://ffmpeg.org)
   - Windows:
     1. Install from [FFmpeg.org](https://ffmpeg.org)
     2. Place `ffmpeg`, `ffplay` and `ffprobe` either in the `C:\Windows` folder, or in the same folder with the `twitter.py` file
3. Copy `twitter.py` into a folder of your choice
4. Create a folder named `tw-cache` in the same place as `twitter.py`
   - This is the location to save videos. If you choose to opt out of this step, videos will not be saved, and only thumbnails shown.
5. Install dependencies
   - Windows:
     - `py -m pip install -U discord.py aiohttp aiohttp[speedups] requests`
   - Linux:
     - `python3 -m pip install -U discord.py aiohttp aiohttp[speedups] requests`
   - macOS:
     - `python3 -m pip install -U discord.py aiohttp aiohttp[speedups] requests`


# Customization
This is necessary to set up your bot properly

From top to bottom, this is the order:
1. [Twitter API tokens](https://github.com/VoxelPrismatic/twitter-logging/wiki/Creating-Twitter-API-keys)
2. [Followed tweeters](https://github.com/VoxelPrismatic/twitter-logging/wiki/How-to-follow-tweeters)
3. [Discord bot token](https://github.com/VoxelPrismatic/twitter-logging/wiki/Creating-the-Discord-bot)
4. [Twitter link archiving channels](https://github.com/VoxelPrismatic/twitter-logging/wiki/Twitter-link-archiving-channels)
5. [Tweet refresh frequency](https://github.com/VoxelPrismatic/twitter-logging/wiki/Tweet-refresh-frequency)
6. [Other things](https://github.com/VoxelPrismatic/twitter-logging/wiki/Other-things)

---

If you need help with anything, be sure to DM me on Twitter [@VoxelPrismatic](https://twitter.com/VoxelPrismatic)