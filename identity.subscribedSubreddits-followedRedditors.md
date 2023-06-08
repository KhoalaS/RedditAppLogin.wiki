## Request

    { 
        "id": "ca83defc2e15" 
    }

## Response

    {
        "data": {
            "identity": {
                "subscribedSubreddits": {
                    "edges": [
                        SUBREDDIT_OBJECT
                    ]
                },
                "followedRedditorsInfo": {
                    "edges": [
                        {
                            "node": {
                                "__typename": "Redditor",
                                "profile": {
                                    "id": "t5_******",
                                    "isFavorite": false,
                                    "isNSFW": false,
                                    "isQuarantined": false,
                                    "name": "USERNAME",
                                    "path": "/user/USERNAME/",
                                    "styles": {
                                        "legacyIcon": {
                                            "dimensions": {
                                                "width": 256,
                                                "height": 256
                                            },
                                            "url": "https://styles.redditmedia.com/t5_******/styles/profileIcon_*************.jpg?width=256&height=256&frame=1&auto=webp&crop=256:256,smart&v=enabled&s=606c34f11f76e085d502239e8b1c7e415fcf0120"
                                        },
                                        "legacyPrimaryColor": null,
                                        "icon": "https://styles.redditmedia.com/t5_******/styles/profileIcon_*************.jpg?width=256&height=256&frame=1&auto=webp&crop=256:256,smart&v=enabled&s=606c34f11f76e085d502239e8b1c7e415fcf0120"
                                    },
                                    "subscribers": 0,
                                    "title": "TITLE",
                                    "wls": "NO_ADS",
                                    "redditorInfo": {
                                        "__typename": "Redditor",
                                        "id": "t2_ami1k",
                                        "prefixedName": "u/USERNAME",
                                        "snoovatarIcon": null
                                    }
                                }
                            }
                        }
                    ]
                }
            }
        }
    }

## SUBREDDIT_OBJECT

    {
        "node": {
            "__typename": "Subreddit",
            "id": "t5_5vej89",
            "styles": {
                "legacyIcon": null,
                "primaryColor": "#FF8718",
                "icon": "https://styles.redditmedia.com/t5_5vej89/styles/communityIcon_ywhwrrd63dea1.png"
            },
            "name": "OneOrangeBraincell",
            "subscribers": 384807,
            "title": "OneOrangeBraincell",
            "type": "PUBLIC",
            "path": "/r/OneOrangeBraincell/",
            "isFavorite": false,
            "isNSFW": false,
            "isQuarantined": false,
            "isSubscribed": true,
            "wls": "ALL_ADS",
            "prefixedName": "r/OneOrangeBraincell",
            "postFlairSettings": {
                "position": "RIGHT",
                "isEnabled": true,
                "isSelfAssignable": true
            },
            "isThumbnailsEnabled": true,
            "isFreeFormReportingAllowed": false,
            "isPredictionsTournamentAllowed": false,
            "isPredictionAllowed": false
        }
    }
