These are my current `settings.json`. Basically it will try to find a cached version first and attempt to download it. If it can't find a cached version, then it will find the next best uncached version and add it. If it's not added to the Plex library after these 2 iterations, then it gets added to the ignore list (configured as local file).

```json
{
    "Content Services": [
        "Plex",
        "Trakt",
        "Overseerr"
    ],
    "Plex users": [
        [
            "admin",
            "___TOKEN_PLACEHOLDER___"
        ]
    ],
    "Plex auto remove": "none",
    "Trakt users": [
        [
            "my_trakt_user",
            "___TOKEN_PLACEHOLDER___"
        ]
    ],
    "Trakt lists": [
        "/users/garycrawfordgc/lists/latest-releases"
    ],
    "Trakt auto remove": "movie",
    "Trakt early movie releases": "true",
    "Overseerr users": [
        "all"
    ],
    "Overseerr API Key": "",
    "Overseerr Base URL": "",
    "Library collection service": [
        "Plex Library"
    ],
    "Library update services": [
        "Plex Libraries"
    ],
    "Library ignore services": [
        "Local Ignore List"
    ],
    "Trakt library user": [],
    "Trakt refresh user": [],
    "Plex library refresh": [
        "1",
        "2"
    ],
    "Plex library partial scan": "true",
    "Plex library refresh delay": "90",
    "Plex server address": "https://my-plex-host.com:32400",
    "Plex library check": [],
    "Plex ignore user": "admin",
    "Trakt ignore user": "",
    "Local ignore list path": "./",
    "Jellyfin API Key": "",
    "Jellyfin server address": "http://localhost:8096",
    "Sources": [
        "torrentio",
        "zilean",
        "mediafusion",
        "yts",
        "limetorrents",
        "magnetDL",
        "rarbgv2"
    ],
    "Versions": [
        [
            "1080p SDR",
            [
                [
                    "retries",
                    "<=",
                    "1"
                ],
                [
                    "media type",
                    "all",
                    ""
                ],
                [
                    "airtime offset",
                    "==",
                    "12"
                ]
            ],
            "en",
            [
                [
                    "cache status",
                    "requirement",
                    "cached",
                    ""
                ],
                [
                    "resolution",
                    "requirement",
                    "<=",
                    "1080"
                ],
                [
                    "resolution",
                    "preference",
                    "highest",
                    ""
                ],
                [
                    "title",
                    "preference",
                    "include",
                    "(265|HEVC|AV1)"
                ],
                [
                    "title",
                    "preference",
                    "include",
                    "(GALAXYTV|PSA|RARBG)"
                ],
                [
                    "title",
                    "requirement",
                    "exclude",
                    "(x265.*avi$)"
                ],
                [
                    "title",
                    "requirement",
                    "exclude",
                    "([^A-Z0-9]|HD|HQ)(CAM|T(ELE)?(S(YNC)?|C(INE)?)|ADS|HINDI|TAMIL|TELUGU|DVDSCR|2160|4K)([^A-Z0-9]|RIP|$)"
                ],
                [
                    "title",
                    "requirement",
                    "exclude",
                    "[^A-Z0-9](3D|HDR|RUS|RUDUB)[^A-Z0-9]"
                ],
                [
                    "title",
                    "preference",
                    "include",
                    "(EXTENDED|REMASTERED|DIRECTORS|THEATRICAL|UNRATED|UNCUT|CRITERION|ANNIVERSARY|COLLECTORS|LIMITED|SPECIAL|DELUXE|SUPERBIT|RESTORED|REPACK)"
                ],
                [
                    "bitrate",
                    "preference",
                    "lowest",
                    ""
                ],
                [
                    "seeders",
                    "preference",
                    "highest",
                    ""
                ],
                [
                    "size",
                    "requirement",
                    ">=",
                    "0.1"
                ]
            ]
        ],
        [
            "1080p SDR Uncached Fallback",
            [
                [
                    "retries",
                    "==",
                    "1"
                ],
                [
                    "media type",
                    "all",
                    ""
                ],
                [
                    "airtime offset",
                    "==",
                    "12"
                ]
            ],
            "en",
            [
                [
                    "cache status",
                    "requirement",
                    "uncached",
                    ""
                ],
                [
                    "resolution",
                    "requirement",
                    "<=",
                    "1080"
                ],
                [
                    "resolution",
                    "preference",
                    "highest",
                    ""
                ],
                [
                    "title",
                    "preference",
                    "include",
                    "(265|HEVC|AV1)"
                ],
                [
                    "title",
                    "preference",
                    "include",
                    "(GALAXYTV|PSA|RARBG)"
                ],
                [
                    "title",
                    "requirement",
                    "exclude",
                    "([^A-Z0-9]|HD|HQ)(CAM|T(ELE)?(S(YNC)?|C(INE)?)|ADS|HINDI|TAMIL|TELUGU|DVDSCR|2160|4K)([^A-Z0-9]|RIP|$)"
                ],
                [
                    "title",
                    "requirement",
                    "exclude",
                    "[^A-Z0-9](3D|HDR|RUS|RUDUB)[^A-Z0-9]"
                ],
                [
                    "title",
                    "preference",
                    "include",
                    "(EXTENDED|REMASTERED|DIRECTORS|THEATRICAL|UNRATED|UNCUT|CRITERION|ANNIVERSARY|COLLECTORS|LIMITED|SPECIAL|DELUXE|SUPERBIT|RESTORED|REPACK)"
                ],
                [
                    "seeders",
                    "requirement",
                    ">=",
                    "1"
                ],
                [
                    "seeders",
                    "preference",
                    "highest",
                    ""
                ],
                [
                    "bitrate",
                    "preference",
                    "lowest",
                    ""
                ],
                [
                    "size",
                    "requirement",
                    ">=",
                    "0.1"
                ]
            ]
        ]
    ],
    "Special character renaming": [
        [
            "&",
            "and"
        ],
        [
            "\u00fc",
            "ue"
        ],
        [
            "\u00e4",
            "ae"
        ],
        [
            "\u00e2",
            "a"
        ],
        [
            "\u00e1",
            "a"
        ],
        [
            "\u00e0",
            "a"
        ],
        [
            "\u00f6",
            "oe"
        ],
        [
            "\u00f4",
            "o"
        ],
        [
            "\u014d",
            "o"
        ],
        [
            "\u00df",
            "ss"
        ],
        [
            "\u00e9",
            "e"
        ],
        [
            "\u00e8",
            "e"
        ],
        [
            "\u00ee",
            "i"
        ],
        [
            "sh!t",
            "shit"
        ],
        [
            "f**k",
            "fuck"
        ],
        [
            "f**king",
            "fucking"
        ],
        [
            "?",
            ""
        ],
        [
            ":",
            ".?"
        ],
        [
            "(",
            ""
        ],
        [
            ")",
            ""
        ],
        [
            "`",
            ""
        ],
        [
            "\u00b4",
            ""
        ],
        [
            ",",
            ""
        ],
        [
            "/",
            "."
        ],
        [
            "!",
            ".?"
        ],
        [
            " - ",
            " "
        ],
        [
            "'",
            ".?"
        ],
        [
            "\u200b",
            ""
        ],
        [
            "*",
            ""
        ],
        [
            " ",
            "."
        ],
        [
            "special.victims.unit",
            "svu"
        ]
    ],
    "Rarbg API Key": "r05xvbq6ul",
    "Jackett Base URL": "http://192.168.17.111:9117",
    "Jackett API Key": "___API_KEY_PLACEHOLDER___",
    "Jackett resolver timeout": "90",
    "Jackett indexer filter": "!status:failing,test:passed",
    "Prowlarr Base URL": "http://127.0.0.1:9696",
    "Prowlarr API Key": "",
    "Orionoid API Key": "",
    "Orionoid Scraper Parameters": [
        [
            "limitcount",
            "5"
        ],
        [
            "sortvalue",
            "popularity"
        ],
        [
            "streamtype",
            "torrent"
        ],
        [
            "filename",
            "true"
        ]
    ],
    "Nyaa parameters": "&c=1_0&s=seeders&o=desc",
    "Nyaa sleep time": "5",
    "Nyaa proxy": "nyaa.si",
    "Torrentio Scraper Parameters": "https://torrentio.strem.fun/sort=qualitysize|qualityfilter=480p,scr,cam/manifest.json",
    "Torrentio Base URL": "https://torrentio.strem.fun",
    "Zilean Base URL": "https://zilean.elfhosted.com",
    "Mediafusion Base URL": "https://mediafusion.elfhosted.com",
    "Mediafusion API Key": "",
    "Mediafusion Request Timeout": 60,
    "Mediafusion Rate Limit": 10,
    "Mediafusion Scraper Parameters": "",
    "Comet Request Timeout": 60,
    "Comet Rate Limit": 10,
    "Comet Scraper Parameters": "https://comet.elfhosted.com/eyJpbmRleGVycyI6WyJiaXRzZWFyY2giLCJlenR2IiwidGhlcGlyYXRlYmF5IiwidGhlcmFyYmciLCJ5dHMiXSwibWF4UmVzdWx0cyI6MCwibWF4U2l6ZSI6MCwicmVzdWx0Rm9ybWF0IjpbIkFsbCJdLCJyZXNvbHV0aW9ucyI6WyJBbGwiXSwibGFuZ3VhZ2VzIjpbIkFsbCJdLCJkZWJyaWRTZXJ2aWNlIjoicmVhbGRlYnJpZCIsImRlYnJpZEFwaUtleSI6IlVST1pWRVhQWTJCU0lQNEVDVE9JS0RGWENDNlg1WkZRV05GUkVLUzU2T1NPQ080RVpUREEiLCJkZWJyaWRTdHJlYW1Qcm94eVBhc3N3b3JkIjoiIn0=/manifest.json",
    "Debrid Services": [
        "Real Debrid"
    ],
    "Tracker specific Debrid Services": [],
    "Real Debrid API Key": "___API_KEY_PLACEHOLDER___",
    "All Debrid API Key": "",
    "Premiumize API Key": "",
    "Debrid Link API Key": "",
    "Put.io API Key": "",
    "Torbox API Key": "",
    "Show Menu on Startup": "true",
    "Debug printing": "true",
    "Log to file": "true",
    "Watchlist loop interval (sec)": "14400",
    "version": [
        "2.101",
        "Settings compatible update",
        []
    ]
}