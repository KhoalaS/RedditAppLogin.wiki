Documentation for the internal Reddit GraphQL API.

## Request
Required:
- advancedConfiguration
- experienceInputs
<p></p>

    {
        "id": "769ee26e130d",
        "variables": {
            "adContext": {
                "clientSignalSessionData": {
                    "adsSeenCount": 2,
                    "sessionStartTime": "2023-06-08T15:00:39.147000+0000",
                    "totalPostsSeenCount": 1
                },
                "deviceAdId": "033cb00d-a86e-41fe-97dc-5e0e0a2bb164",
                "distance": null,
                "layout": "CARD"
            },
            "advancedConfiguration": {
                "eligibleExperienceOverrides": []
            },
            "experienceInputs": [
                "REONBOARDING_IN_FEED"
            ],
            "feedContext": {
                "enabledFeatures": [
                    "COMMENT_POST_UNITS"
                ]
            },
            "forceAds": {},
            "includeAnnouncements": true,
            "includeAwards": false,
            "includeCommentPostUnits": false,
            "includeExposureEvents": false,
            "includePostStats": true,
            "includeTopicRecommendations": true,
            "interestTopicIds": [],
            "pageSize": 7,
            "servingId": "6d1a2d03-1bcc-4060-b1d0-44d1316939bb",
            "sort": "BEST"
        }
    }

## Response

- endCursor: Base64 of the last post-ID
- edges: Array of Post-Objects
<p></p>

    {
        "data": {
            "featuredAnnouncements": null,
            "postFeed": {
                "elements": {
                    "pageInfo": {
                        "__typename": "PageInfo",
                        "hasNextPage": true,
                        "endCursor": "dDNfMTQzaGp5dA=="
                    },
                    "dist": 1,
                    "edges": [
                        {
                            "node": NODE_OBJECT
                        }
                    ]
                }
            }
        }
    }

## NODE_OBJECT

    {
        "__typename": "SubredditPost",
        "id": "t3_143hjyt",
        "createdAt": "2023-06-07T16:16:52.259000+0000",
        "editedAt": null,
        "title": "I am watching you!",
        "url": "https://v.redd.it/f3mgmz75fm4b1",
        "content": null,
        "domain": "v.redd.it",
        "isSpoiler": false,
        "isNsfw": false,
        "isLocked": false,
        "isSaved": false,
        "isReactAllowed": false,
        "isHidden": false,
        "isGildable": true,
        "isCrosspostable": true,
        "isScoreHidden": false,
        "isArchived": false,
        "isStickied": false,
        "isPollIncluded": false,
        "isFollowed": false,
        "isContestMode": false,
        "distinguishedAs": null,
        "voteState": "NONE",
        "score": 3286.0,
        "commentCount": 37.0,
        "viewCount": null,
        "authorFlair": null,
        "flair": {
            "__typename": "PostFlair",
            "type": "richtext",
            "text": "We found a smart one! \ud83e\udde0",
            "richtext": "[{\"e\":\"text\",\"t\":\"We found a smart one! \\ud83e\\udde0\"}]",
            "textColor": "DARK",
            "template": {
                "id": "f176fc5a-9ddc-11ec-8999-ba6aa582c884",
                "isEditable": false,
                "backgroundColor": "#FF8717"
            }
        },
        "authorInfo": {
            "__typename": "Redditor",
            "id": "t2_3jh39yrj",
            "name": "MyroLM",
            "isCakeDayNow": false,
            "icon": {
                "__typename": "MediaSource",
                "url": "https://styles.redditmedia.com/t5_225jew/styles/profileIcon_snooe160de3b-c1f4-41f4-8383-192f4459ad85-headshot.png",
                "dimensions": {
                    "width": 256,
                    "height": 256
                }
            },
            "iconSmall": {
                "__typename": "MediaSource",
                "url": "https://styles.redditmedia.com/t5_225jew/styles/profileIcon_snooe160de3b-c1f4-41f4-8383-192f4459ad85-headshot.png?width=50&height=50&frame=1&auto=webp&crop=50:50,smart&v=enabled&s=200d7097be0f217868ec582dfb5f06727ecb72a3",
                "dimensions": { "width": 50, "height": 50 }
            },
            "snoovatarIcon": {
                "__typename": "MediaSource",
                "url": "https://i.redd.it/snoovatar/avatars/e160de3b-c1f4-41f4-8383-192f4459ad85.png",
                "dimensions": {
                    "width": 380,
                    "height": 600
                }
            },
            "profile": { "isNsfw": true },
            "accountType": null
        },
        "isThumbnailEnabled": true,
        "thumbnail": {
            "__typename": "MediaSource",
            "url": "https://b.thumbs.redditmedia.com/3yan1bH_YGM4mVLmUHMl6Rb08iZ8qtNoro3a4aFhEfQ.jpg",
            "dimensions": { "width": 140, "height": 140 }
        },
        "media": {
            "__typename": "Media",
            "previewMediaId": "zF7fgSetSTNpwFn7lN_FjcFxVSOBLLwfuLnZyUNEbTo",
            "still": {
                "__typename": "StillMedia",
                "source": {
                    "__typename": "MediaSource",
                    "url": "https://external-preview.redd.it/14QoBHkgWZT-bR9aF8X0Gjc1M36Bw61UgdKD2FskK9A.png?format=pjpg&auto=webp&v=enabled&s=5505d31268148358f5b648f38ab50d263255533b",
                    "dimensions": {
                        "width": 432,
                        "height": 640
                    }
                },
                "small": {
                    "__typename": "MediaSource",
                    "url": "https://external-preview.redd.it/14QoBHkgWZT-bR9aF8X0Gjc1M36Bw61UgdKD2FskK9A.png?width=108&crop=smart&format=pjpg&auto=webp&v=enabled&s=946b628dcd709cd582b53a3286413826f926fdd4",
                    "dimensions": {
                        "width": 108,
                        "height": 160
                    }
                },
                "medium": {
                    "__typename": "MediaSource",
                    "url": "https://external-preview.redd.it/14QoBHkgWZT-bR9aF8X0Gjc1M36Bw61UgdKD2FskK9A.png?width=216&crop=smart&format=pjpg&auto=webp&v=enabled&s=e22269089653bcb3c281a1f50db75788793f314b",
                    "dimensions": {
                        "width": 216,
                        "height": 320
                    }
                },
                "large": {
                    "__typename": "MediaSource",
                    "url": "https://external-preview.redd.it/14QoBHkgWZT-bR9aF8X0Gjc1M36Bw61UgdKD2FskK9A.png?width=320&crop=smart&format=pjpg&auto=webp&v=enabled&s=82432412a76d295c8b842ac8d22fd7104585d1ef",
                    "dimensions": {
                        "width": 320,
                        "height": 474
                    }
                },
                "xlarge": null,
                "xxlarge": null,
                "xxxlarge": null
            },
            "obfuscated_still": {
                "__typename": "StillMedia",
                "source": null,
                "small": null,
                "medium": null,
                "large": null,
                "xlarge": null,
                "xxlarge": null,
                "xxxlarge": null
            },
            "animated": null,
            "streaming": {
                "__typename": "StreamingMedia",
                "hlsUrl": "https://v.redd.it/f3mgmz75fm4b1/HLSPlaylist.m3u8?f=sd%2ChlsSpecOrder&v=1&a=1688776102%2CY2NhNDg1OWYzMTU3OGVlMDQ2OTNkM2JiNDM2ZTQ5Yzc3ZDI3YWNjMTBhYjE4NjI4ZjRjZDRjNDYxZTViNjE3ZQ%3D%3D",
                "dashUrl": "https://v.redd.it/f3mgmz75fm4b1/DASHPlaylist.mpd?f=sd%2ChlsSpecOrder&v=1&a=1688776102%2CN2Q1ZWIzODJhMWY4ZjMzMTFlNzE4MjJiMDExNGU0ZGQ3NGQ2N2ZmZDE2OWRlMTJlYTQzOTJlN2YyODRmMDQ0OQ%3D%3D",
                "scrubberMediaUrl": "https://v.redd.it/f3mgmz75fm4b1/DASH_96.mp4",
                "dimensions": {
                    "width": 324,
                    "height": 480
                },
                "duration": 8,
                "isGif": false
            },
            "video": null,
            "packagedMedia": {
                "__typename": "PackagedMedia",
                "muxedMp4s": {
                    "low": {
                        "url": "https://packaged-media.redd.it/f3mgmz75fm4b1/muxed-low.mp4?m=DASHPlaylist.mpd&v=1&e=1686187702&s=88efa6869fb4da723f84046dd5e61624ed31d62d"
                    },
                    "medium": {
                        "url": "https://packaged-media.redd.it/f3mgmz75fm4b1/muxed-medium.mp4?m=DASHPlaylist.mpd&v=1&e=1686187702&s=451b10507df5758c7742470915a339afef49ea7b"
                    },
                    "high": {
                        "url": "https://packaged-media.redd.it/f3mgmz75fm4b1/muxed-high.mp4?m=DASHPlaylist.mpd&v=1&e=1686187702&s=3671e0119a63efecc916b20e5dc7e838bc460766"
                    },
                    "highest": {
                        "url": "https://packaged-media.redd.it/f3mgmz75fm4b1/muxed.mp4?m=DASHPlaylist.mpd&v=1&e=1686187702&s=e042cdf943c6b9ddfef5e70da697d2607e9c0322"
                    },
                    "recommended": {
                        "url": "https://packaged-media.redd.it/f3mgmz75fm4b1/muxed-medium.mp4?m=DASHPlaylist.mpd&v=1&e=1686187702&s=451b10507df5758c7742470915a339afef49ea7b"
                    }
                }
            },
            "typeHint": "VIDEO",
            "download": {
                "__typename": "MediaDownload",
                "url": "https://packaged-media.redd.it/f3mgmz75fm4b1/muxed-high.mp4?m=DASHPlaylist.mpd&v=1&e=1686187702&s=3671e0119a63efecc916b20e5dc7e838bc460766"
            }
        },
        "moderationInfo": null,
        "suggestedCommentSort": null,
        "discussionType": "COMMENT",
        "permalink": "/r/OneOrangeBraincell/comments/143hjyt/i_am_watching_you/",
        "isSelfPost": false,
        "postHint": "HOSTED_VIDEO",
        "postEventInfo": null,
        "gallery": null,
        "predictionTournament": null,
        "audioRoom": null,
        "talkRoom": null,
        "poll": null,
        "outboundLink": {
            "url": "https://v.redd.it/f3mgmz75fm4b1",
            "expiresAt": "2023-06-08T05:28:22.134000+0000"
        },
        "postStats": { "shareAllTotal": 385 },
        "upvoteRatio": 0.9965484781926577,
        "reactedFrom": null,
        "attributionInfo": null,
        "crowdControlLevel": "OFF",
        "isCrowdControlFilterEnabled": false,
        "languageCode": "en",
        "isTranslatable": true,
        "subreddit": {
            "__typename": "Subreddit",
            "id": "t5_5vej89",
            "name": "OneOrangeBraincell",
            "prefixedName": "r/OneOrangeBraincell",
            "isQuarantined": false,
            "title": "OneOrangeBraincell",
            "type": "PUBLIC",
            "subscribersCount": 384785.0,
            "isNsfw": false,
            "isSubscribed": true,
            "isThumbnailsEnabled": true,
            "isFavorite": false,
            "path": "/r/OneOrangeBraincell/",
            "styles": {
                "icon": "https://styles.redditmedia.com/t5_5vej89/styles/communityIcon_ywhwrrd63dea1.png?width=256&height=256&frame=1&auto=webp&crop=256:256,smart&v=enabled&s=b8ae424634fb9056525aa6901ee85040d3855386",
                "legacyIcon": null,
                "primaryColor": "#FF8718",
                "bannerBackgroundImage": null,
                "legacyBannerBackgroundImage": "",
                "legacyPrimaryColor": null
            },
            "modPermissions": null,
            "isTitleSafe": false,
            "isUserBanned": false,
            "isMediaInCommentsSettingShown": true,
            "allowedMediaInComments": [
                "GIPHY",
                "STATIC",
                "EXPRESSION"
            ],
            "isMuted": false,
            "isChannelsEnabled": false,
            "answerableQuestions": [],
            "publicDescriptionText": "A sub dedicated to derpy orange cats!\n\n\n\n\"It is widely believed that all orange cats share one communal brain cell\"  -Unknown",
            "originalContentCategories": [],
            "whitelistStatus": "ALL_ADS",
            "karma": {
                "fromComments": 10.0,
                "fromPosts": 0.0
            }
        },
        "crosspostRoot": null
    }
