## Request

    {
        "id": "6e7c765c9971",
        "variables": {
            "fetchSubscribed": true,
            "fetchFollowed": true,
            "fetchModerated": true,
            "limit": 5000
        }
    }


## Response

    {
        "data": {
            "identity": {
                "subscribedSubreddits": {
                    "edges": [
                        SUBREDDIT_OBJECT
                    ],
                    "pageInfo": {
                        "__typename": "PageInfo",
                        "hasNextPage": false,
                        "endCursor": "dDVfNXZlajg5"
                    }
                },
                "followedRedditorsInfo": {
                    "edges": [
                        REDDITOR_OBJECT
                    ],
                    "pageInfo": {
                        "__typename": "PageInfo",
                        "hasNextPage": false,
                        "endCursor": "dDJfYW1pMWs="
                    }
                },
                "redditor": {
                    "moderatedSubreddits": {
                        "edges": [],
                        "pageInfo": {
                            "__typename": "PageInfo",
                            "hasNextPage": false,
                            "endCursor": null
                        }
                    }
                }
            }
        }
    }

## SUBREDDIT_OBJECT

    {
        "node": {
            "__typename": "Subreddit",
            "id": "t5_3imk3",
            "name": "blurrypicturesofcats",
            "prefixedName": "r/blurrypicturesofcats",
            "styles": {
                "legacyIcon": null,
                "legacyPrimaryColor": "#FF66AC",
                "primaryColor": "#373C3F",
                "icon": "https://styles.redditmedia.com/t5_3imk3/styles/communityIcon_7p2723rez3511.png?width=256&height=256&frame=1&auto=webp&crop=256:256,smart&v=enabled&s=3a7546104cc48c421a429de4dfb7c7bd09bb77e2"
            },
            "isFavorite": false,
            "isSubscribed": true,
            "isNsfw": false,
            "type": "PUBLIC",
            "modPermissions": null
        }
    }

## REDDITOR_OBJECT

    {
        "node": {
            "__typename": "Redditor",
            "profile": {
                "__typename": "Profile",
                "redditorInfo": {
                    "__typename": "Redditor",
                    "prefixedName": "u/USERNAME"
                },
                "id": "t5_******",
                "name": "u_USERNAME",
                "styles": {
                    "legacyIcon": {
                        "url": "https://styles.redditmedia.com/t5_******/styles/profileIcon_*************.jpg?width=256&height=256&frame=1&auto=webp&crop=256:256,smart&v=enabled&s=606c34f11f76e085d502239e8b1c7e415fcf0120"
                    },
                    "legacyPrimaryColor": null,
                    "icon": "https://styles.redditmedia.com/t5_******/styles/profileIcon_*************.jpg?width=256&height=256&frame=1&auto=webp&crop=256:256,smart&v=enabled&s=606c34f11f76e085d502239e8b1c7e415fcf0120"
                },
                "isSubscribed": true,
                "isFavorite": false,
                "isNsfw": false
            }
        }
    }



