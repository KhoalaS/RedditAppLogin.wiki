## Request

    {
        "id": "613fdaf1f778",
        "variables": {
            "name": "USERNAME"
        }
    }

## Response

    {
        "data": {
            "redditorInfoByName": {
                "__typename": "Redditor",
                "id": "t2_********",
                "name": "USERNAME",
                "isPremiumMember": false,
                "isVerified": true,
                "isProfileAvailable": true,
                "accountType": null,
                "profile": {
                    "subscribersCount": 0.0,
                    "createdAt": "2019-09-20T17:56:49.788000+0000",
                    "allowedPostTypes": [
                        "LINK",
                        "IMAGE",
                        "VIDEO",
                        "TEXT",
                        "SPOILER",
                        "POLL",
                        "GALLERY"
                    ],
                    "socialLinks": []
                },
                "karma": {
                    "total": 4345.0,
                    "fromAwardsGiven": 148.0,
                    "fromAwardsReceived": 88.0,
                    "fromPosts": 1739.0,
                    "fromComments": 2370.0
                },
                "snoovatarIcon": {
                    "url": "https://i.redd.it/snoovatar/avatars/*.png"
                },
                "isAcceptingFollowers": true
            }
        }
    }
