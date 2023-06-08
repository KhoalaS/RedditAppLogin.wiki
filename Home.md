Documentation for the GraphQL API can be found here.

The names on the sidebar have the following schema:

_ToplevelObject_._InterestedObject_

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

The _ToplevelObject_ would be _identity_ and the _InterestedObject_ would be _snoovatarIcon_.
The parent Object _redditor_ will not be included in the name of the "Endpoint".
