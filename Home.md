Documentation for the GraphQL API can be found here.

Despite using GraphQl, the API is implemented in a way that overfetches a lot of data. Requests are ID based. The client provides an
ID and optional Variables in every request. This is kinda counterproductive to the GraphQl philosophy, that the client only requests the 
data that it needs right now. 

The names on the sidebar have the following schema:

[__ToplevelObject__.]__InterestedObject__ [__InterestedObject__ ...]

For example say we make a request and get the following response:

    {
        "data": {
            "econSpecialEvents": {
                "__typename": "EconSpecialEvents",
                "avatarMarketingEvents": []
            },
            "identity": {
                "createdAt": "2019-09-20T17:56:49.788000+0000",
                "redditor": {
                    "snoovatarIcon": {
                        "url": "https://i.redd.it/snoovatar/avatars/db8f20fc-d414-4785-8959-25bcc00cf2f7.png"
                    }
                }
            }
        }
    }

The __ToplevelObject__ would be __identity__ and the __InterestedObject__ would be __snoovatarIcon__.
The parent Object __redditor__ will not be included in the name of the "Endpoint".

If the data is only nested two times, we will skip the __ToplevelObject__ entirely. Example [trophies](https://github.com/KhoalaS/RedditAppLogin/wiki/trophies) Endpoint.

We sometimes need to give Endpoints more context because they are similar to others yet distinct. Example [postFeed.home](https://github.com/KhoalaS/RedditAppLogin/wiki/postFeed.home) Endpoint, the .home indicates that this Endpoint will respond with the Homefeed. 
