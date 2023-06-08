## Request

    {
        "id": "f26daed5146e",
        "variables": {
            "username": "USERNAME",
            "sort": "HOT",
            "filter": "POSTS_SETS",
            "includeAwards": false,
            "includePostStats": true
        }
    }

## Response

    {
        "data": {
            "postFeed": {
                "__typename": "Redditor",
                "elements": {
                    "pageInfo": {
                        "__typename": "PageInfo",
                        "hasNextPage": true,
                        "endCursor": "dDNfcGE5aWdk"
                    },
                    "dist": null,
                    "edges": [
                        POST_OBJECT
                    ]
                },
                "profile": {
                    "__typename": "Profile",
                    "stickyPosts": []
                }
            },
            "identity": {
                "settings": {
                    "postSetSettings": {
                        "maxPostsPerPostSet": 5
                    }
                }
            }
        }
    }

## [POST_OBJECT](https://github.com/KhoalaS/RedditAppLogin/wiki/postFeed.home#post_object)