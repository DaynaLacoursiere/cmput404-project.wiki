
# SquireSpace

[Hindle API Spec] https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/example-article.json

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




## Debug API [/debug]



GET /api/: 127.0.0.1:8000/api

To get a JSON list of all users, make a get request to api/users/ ie. curl http://127.0.0.1:8000/api/users/

To get a specific user's JSON, make a get request to api/user ie. curl http://127.0.0.1:8000/api/users/2

To add user, POST JSON to api/users/ ie. curl -X POST http://127.0.0.1:8000/api/users/ -d '{"username":"xxz", "email":"xx@x.ca"}' -H "Content-Type: application/json"

