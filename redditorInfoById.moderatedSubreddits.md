## Request

    {
        "id": "1d19c8920e51",
        "variables": {
            "user_id": "t2_********"
        }
    }

## Response

    {
        "data": {
            "redditorInfoById": {
                "__typename": "Redditor",
                "moderatedSubreddits": {
                    "pageInfo": {
                        "hasNextPage": false,
                        "endCursor": null
                    },
                    "edges": [
                         ???
                    ]
                }
            }
        }
    }

I dont moderate any Subreddits so dont know what this returns in the edges array.