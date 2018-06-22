You may have realized by now that in order to run PenguBot v2.x you need a config.json file. Below is an empty config.json file which you need to fill with correct information to be able to run the bot. The file should go in the root directory where package.json exists.

    {
        "main": {
            "version": "2.0.2",
            "token": "xxxx",
            "shards": "auto",
            "patreon": false,
            "status": false
        },
        "keys": {
            "sentry": "xxxx",
            "dbl": "xxxx",
            "dbpw": "xxxx",
            "b4d": "xxxx",
            "bitly": "xxxx",
            "weeb": "xxxx",
            "idiotic": "xxxx",
            "weather": {
                "darksky": "xxxx",
                "google": "xxxx"
            },
            "music": {
                "youtube": "xxx",
                "twitch": "xxxx",
                "host": "xxxx",
                "password": "xxxx",
                "lyrics": "xxxx"
            },
            "games": {
                "fortnite": "xxxx",
                "pubg": "xxxx",
                "crapi": "xxxx"
            }
        },
        "nodes": [
            { "host": "xxxx", "port": xxxx, "region": "us-west", "password": "xxxx" },
        ],
        "regions": {
            "defaultRegion": "us",
            "defaultRegions": {
                    "asia": ["sydney", "singapore", "japan", "hongkong"],
                    "eu": ["london", "frankfurt", "amsterdam", "russia", "eu-central", "eu-west"],
                    "us": ["us-central", "us-west", "us-east", "us-south", "brazil"]
            }
        },
        "restnode": {
            "url": "http://xxxx:xxxx",
            "password": "xxxx"
        },
        "webhooks": {
            "guildEvent": "---",
            "status": "---",
            "cleaner": "---"
        },
        "database": {
            "host": "localhost",
            "port": 28015,
            "database": "pengubot",
        }
    }