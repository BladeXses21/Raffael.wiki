# Prerequisites
## Create a Discord Application
- go to the [Discord Developer portal](https://discord.com/developers/applications)
- create a new application + bot
- create a bot invitelink using it's client id [here](https://discordapi.com/permissions.html)
- save the bot token for later
## Install everything is necessary 
follow [those](https://github.com/BladeXses21/Raffael) instructions

# Installation

## Configuration
- run `git clone https://github.com/BladeXses21/Raffael.git`
- go into the folder with `cd Raffael/main/src/`
- add config.py and write the following constants in it
```
TOKEN = 'BOT TOKEN'
MONGO_URL = "YOUR MONGO URL" 
PREFIX = '!'

GUILD_IDS = [
    guilds_id,
]

PERMISSIONS_ROLE_FOR_USER = [
    ur discord id,
    id ur friends,
]

MAIN_CHANNEL_ID = discord channel id

MAX_AGE = only int
MIN_AGE = only int

MIN_NAME_SIZE = only int
MAX_NAME_SIZE = only int
```
## Invitation 
- invite the bot to your server, you will find a link to it [here](https://discord.com/developers/applications/) 
- select your bot and go to link generation tab and create it with rights to "application commands" and "bot" 
- administrator rights only at your own peril and risk

# Bot Raising

- run the bot anywhere on your machine or on a remote server
- go to your server and in the desired chat for dating, ask the command