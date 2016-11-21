FORMAT: 1A
HOST: http://polls.apiblueprint.org/

# SquireSpace

[Hindle API Spec] https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/example-article.json

Endpoints not prefixed yet - use localhost/api.

This documentation was edited using [Apiary](app.apiary.io).

## Questions Collection [/questions]




### List All Questions [GET]

+ Response 200 (application/json)

        [
            {
                "question": "Favourite programming language?",
                "published_at": "2015-08-05T08:40:51.620Z",
                "choices": [
                    {
                        "choice": "Swift",
                        "votes": 2048
                    }, {
                        "choice": "Python",
                        "votes": 1024
                    }, {
                        "choice": "Objective-C",
                        "votes": 512
                    }, {
                        "choice": "Ruby",
                        "votes": 256
                    }
                ]
            }
        ]

### Create a New Question [POST]

You may create your own question using this action. It takes a JSON
object containing a question and a collection of answers in the
form of choices.

+ Request (application/json)

        {
            "question": "Favourite programming language?",
            "choices": [
                "Swift",
                "Python",
                "Objective-C",
                "Ruby"
            ]
        }

+ Response 201 (application/json)

    + Headers

            Location: /questions/2

    + Body

            {
                "question": "Favourite programming language?",
                "published_at": "2015-08-05T08:40:51.620Z",
                "choices": [
                    {
                        "choice": "Swift",
                        "votes": 0
                    }, {
                        "choice": "Python",
                        "votes": 0
                    }, {
                        "choice": "Objective-C",
                        "votes": 0
                    }, {
                        "choice": "Ruby",
                        "votes": 0
                    }
                ]
            }




## Debug API [/debug]



GET /api/: 127.0.0.1:8000/api

To get a JSON list of all users, make a get request to api/users/ ie. curl http://127.0.0.1:8000/api/users/

To get a specific user's JSON, make a get request to api/user ie. curl http://127.0.0.1:8000/api/users/2

To add user, POST JSON to api/users/ ie. curl -X POST http://127.0.0.1:8000/api/users/ -d '{"username":"xxz", "email":"xx@x.ca"}' -H "Content-Type: application/json"

