You may have realized by now that in order to run PenguBot v2.x you need a config.json file. Below is an empty config.json file which you need to fill with correct information to be able to run the bot. The file should go in the root directory where package.json exists.

    {
        "main": {
            "version": "2.0.1",
            "token": "BotTokenHere",
            "shards": "auto",
            "patreon": "false"
        },
        "mongo": {
            "url": "mongodb://IPAddress:Port",
            "database": "YourDataBaseName"
        },
        "keys": {
            "dbl": "DiscordBots.org Token",
            "dbpw": "bots.discord.pw token",
            "bitly": "Bit.ly Token",
            "weeb": "Weeb.sh Token"
            "weather": {
                "darksky": "DarkSky API Key",
                "google": "Google Geocoding API Key"
             },
            "music": {
                "youtube": "YouTube Data & Analytics Key",
                "twitch": "Twitch Developer Key",
                "host": "lavalink REST API Host Address",
                "password": "lavalink REST API Password",
                "lyrics": "Genius API Key"
             }
        },
        "nodes": [
            { "host": "lavalink ip", "port": 3987, "region": "us-west", "password": "lavalink password" }
        ],
        "webhooks": {
            "guildEvent": "Web Hook Token For Guild Logging"
        }
    }