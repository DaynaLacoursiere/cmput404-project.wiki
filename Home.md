
# SquireSpace

[Hindle API Spec] (https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/example-article.json)

Endpoints not prefixed yet - use service/api instead of service


### Template [GET]

+ Response 200 (application/json)

        [
            {
                "question": "x?",
                "published_at": "x",
                "choices": [
                    {
                        "choice": "x",
                        "votes": "x"
                    }, {
                        "choice": "c",
                        "votes": 1024
                    }
                ]
            }
        ]

### Template [POST]



+ Request (application/json)

        {
            "question": "dsf?",
        }

+ Response 201 (application/json)

    + Headers

            Location: x

    + Body

            {
                "question": "What is?",
                "published_at": "2015-08-05T08:40:51.620Z",
                "choices": [
                    {
                        "choice": "a",
                        "votes": 0
                    }, {
                        "choice": "b",
                        "votes": 0
                    }
                ]
            }



