## Request

    {
        "id": "8956845d4643",
        "variables": {
            "profileNames": ["USERNAME"]
        }
    }

## Response

    {
        "data": {
            "profilesByNames": [
                PROFILE_OBJECT
            ]
        }
    }

## PROFILE_OBJECT

    {
        "__typename": "Profile",
        "redditorInfo": {
            "__typename": "Redditor",
            "prefixedName": "u/USERNAME"
        },
        "id": "t5_******",
        "name": "u_USERNAME",
        "styles": {
            "legacyIcon": {
                "url": "https://styles.redditmedia.com/t5_******/styles/profileIcon_fn3yz7czn9b81.jpg?width=256&height=256&frame=1&auto=webp&crop=256:256,smart&v=enabled&s=606c34f11f76e085d502239e8b1c7e415fcf0120"
            },
            "legacyPrimaryColor": null,
            "legacyBannerBackgroundImage": "https://styles.redditmedia.com/t5_******/styles/profileBanner_pp9k2jdyn9b81.jpg?width=1280&height=384&frame=1&auto=webp&crop=1280:384,smart&v=enabled&s=a0c6acf4e304f359a0a793fda8f887bfd7002159",
            "icon": "https://styles.redditmedia.com/t5_******/styles/profileIcon_fn3yz7czn9b81.jpg?width=256&height=256&frame=1&auto=webp&crop=256:256,smart&v=enabled&s=606c34f11f76e085d502239e8b1c7e415fcf0120"
        },
        "title": "TITLE",
        "description": {
            "markdown": "",
            "richtext": null
        },
        "publicDescriptionText": "Description Text!",
        "subscribersCount": 0.0,
        "activeCount": 8.0,
        "createdAt": "2099-01-01T23:33:32.070000+0000",
        "path": "/user/USERNAME/",
        "isNsfw": false,
        "whitelistStatus": "NO_ADS",
        "isQuarantined": false,
        "allowedPostTypes": [
            "LINK",
            "IMAGE",
            "VIDEO",
            "TEXT",
            "SPOILER",
            "POLL",
            "GALLERY"
        ],
        "isChatPostCreationAllowed": false,
        "isChatPostFeatureEnabled": false,
        "isSpoilerAvailable": true,
        "isPredictionAllowed": false,
        "isUserBanned": false,
        "isContributor": false,
        "modPermissions": null,
        "isSubscribed": true,
        "isFavorite": false,
        "authorFlairSettings": {
            "isEnabled": true,
            "isSelfAssignable": false
        },
        "authorFlair": null,
        "postFlairSettings": {
            "isEnabled": false
        },
        "predictionLeaderboardEntryType": "IN_FEED",
        "isPredictionsTournamentAllowed": false
    }
