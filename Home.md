# Clipper Bot

Discord bot that helps you clip live streams!

The bot can create clip files from live streams and VODs and post it directly to Discord.

Supports optional slash commands.


## How to use

If you are *not* using slash commands, you can use `__help` to get details of individual commands.

From simple to advanced:

![image](https://user-images.githubusercontent.com/76059582/184143606-bad02fbf-aac2-4c48-a354-6515d42272eb.png)

`/c`  
Clip the last 10 seconds.

`/c 30`  
Clip the last 30 seconds.

`/c 2:00 40`  
Clip from 2 minutes ago with a duration of 40 seconds.

`/a` is the same as `/c`, but audio only.

![image](https://user-images.githubusercontent.com/76059582/184143768-ebd9d9a0-dcdf-449b-ae77-0f0a9d9e4837.png)

`/c-timestamp 30:00 1:00`  
Clip the timestamp. If you don't include the stream URL, the last stream in the channel is assumed.

![image](https://user-images.githubusercontent.com/76059582/184143916-80909a73-ef47-4ba5-a42a-e77d2928c097.png)

`/edit 1001232251218981234`
Add edit controls to a clip. The number is either the message id, or the link to the message. You can find either of them on the `...` menu at the upper left of a message on Discord.

`/ss`  Take a screenshot with anime-face detection.

## Setup (for mods)

### Slash commands

By default, all commands are disabled except to the server admins, even if it doesn't appear so in the Discord menu (this is a Discord bug). You need to manually assign roles to the commands.
