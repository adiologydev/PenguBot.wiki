You may have realized by now that in order to run PenguBot v2.x you need a config.json file. Below is an empty config.json file which you need to fill with correct information to be able to run the bot. The file should go in the root directory where package.json exists.

    {
        "main": {
            "version": "2.0.0",
            "token": "BotTokenHere",
            "shards": "auto"
        },
        "mongo": {
            "url": "mongodb://IPAddress:Port",
            "database": "YourDataBaseName"
        },
        "keys": {
            "bitly": "BitlyAPIKeyHere"
        }
    }