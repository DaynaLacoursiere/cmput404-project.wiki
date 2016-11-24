[GET /api/posts/](link)



# SquireSpace

You can view the api in the browser by running server and going to localhost/api/{endpoint}

[ExampleJSON] (https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/example-article.json)

Endpoints not prefixed yet - use service/api instead of service


Endpoints (For description, view links in sidebar):


http://127.0.0.1:8000/api/posts/{uuid}/comments

http://127.0.0.1:8000/api/posts/

http://127.0.0.1:8000/api/author/{uuid}

http://127.0.0.1:8000/api/posts/{POST_ID}/comments

http://127.0.0.1:8000/api/author/{AuthorID}/posts

http://127.0.0.1:8000/api/friends/{authorid}

http://127.0.0.1:8000/api/friends/{authorid1}/{authorid2}

http://127.0.0.1:8000/api/friends/{authorid} [POST]

http://127.0.0.1:8000/api/friendrequest  [POST]

http://127.0.0.1:8000/api/posts/{POST_ID}/comments [POST]

http://127.0.0.1:8000/api/author/



### [GET] /api/posts/


+ Request (application/json)

            GET /api/posts/


+ Response 200 OK
            
            HTTP 200 OK
            Allow: GET, HEAD, OPTIONS
            Content-Type: application/json
            Vary: Accept

            {
                "count": "1000",
                "posts": [],
                "next": "nextpage.com",
                "query": "posts",
                "size": "10",
                "previous": "previous"
            } 



### [GET] /api/posts/


+ Request (application/json)

            GET /api/posts/


+ Response 200 OK
            
            HTTP 200 OK
            Allow: GET, HEAD, OPTIONS
            Content-Type: application/json
            Vary: Accept

            {
                "count": "1000",
                "posts": [
                    {
                        "title": "Red Dragon Sighted",
                        "source": "squirespace",
                        "origin": "squirespace",
                        "description": "this is a post",
                        "contentType": "text/plain",
                        "content": "This is a post with no comments.",
                        "author": {
                            "id": "617948f0-1910-4205-b067-d2056818668e",
                            "host": "squirespace",
                            "displayName": "daniel",
                            "url": "http://aedan.pythonanywhere.com",
                            "github": ""
                        },
                        "categories": "none",
                        "count": "0",
                        "size": "0",
                        "next": "0",
                        "comments": [],
                        "published": "2016-11-24T01:22:52.178000Z",
                        "id": "789f5958-e0e1-4a66-93b2-596562e98c56",
                        "visibility": "public"
                    },
                    {
                        "title": "Trebuchets",
                        "source": "squirespace",
                        "origin": "squirespace",
                        "description": "this is a post",
                        "contentType": "text/plain",
                        "content": "This is a post with a comment.",
                        "author": {
                            "id": "617948f0-1910-4205-b067-d2056818668e",
                            "host": "squirespace",
                            "displayName": "daniel",
                            "url": "http://aedan.pythonanywhere.com",
                            "github": ""
                        },
                        "categories": "none",
                        "count": "0",
                        "size": "0",
                        "next": "0",
                        "comments": [
                            {
                                "author": {
                                    "id": "617948f0-1910-4205-b067-d2056818668e",
                                    "host": "squirespace",
                                    "displayName": "daniel",
                                    "url": "http://aedan.pythonanywhere.com",
                                    "github": ""
                                },
                                "comment": "are awesome",
                                "contentType": "text/plain",
                                "published": "2016-11-24T01:30:07.886000Z",
                                "id": "cb7edf21-ff6c-4476-a648-e41b1e2574ad"
                            }
                        ],
                        "published": "2016-11-24T01:30:33.732000Z",
                        "id": "e96e3031-9468-4311-80e7-b8ac22ea1842",
                        "visibility": "public"
                    }
                ],
                "next": "nextpage.com",
                "query": "posts",
                "size": "10",
                "previous": "previous"
            }