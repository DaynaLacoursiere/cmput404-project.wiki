Prefix all links with api.


# SquireSpace Endpoints





[ExampleJSON] (https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/example-article.json)




Endpoints (For description, view links in sidebar):
Examples are listed below.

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


            http://127.0.0.1:8000/api/posts/

            GET /api/posts/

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


GET /api/posts/789f5958-e0e1-4a66-93b2-596562e98c56/

            HTTP 200 OK
            Allow: GET, HEAD, OPTIONS
            Content-Type: application/json
            Vary: Accept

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
                "published": "2016-11-24T01:22:52.178000Z",
                "id": "789f5958-e0e1-4a66-93b2-596562e98c56",
                "visibility": "public"
            }

            HTTP 200 OK
            Allow: GET, HEAD, OPTIONS
            Content-Type: application/json
            Vary: Accept

            {
                "title": "Trebuchet",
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
                "published": "2016-11-24T01:22:52.178000Z",
                "id": "789f5958-e0e1-4a66-93b2-596562e98c56",
                "visibility": "public"
            }


            http://127.0.0.1:8000/post/e96e3031-9468-4311-80e7-b8ac22ea1842/


# GET /api/author/

HTTP 200 OK
Allow: GET, POST, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

            [
                {
                    "id": "617948f0-1910-4205-b067-d2056818668e",
                    "host": "squirespace",
                    "displayName": "daniel",
                    "url": "http://aedan.pythonanywhere.com",
                    "github": ""
                },
                {
                    "id": "cb7557db-412a-4e95-8dce-432c2aed3098",
                    "host": "squirespace",
                    "displayName": "aedan",
                    "url": "http://aedan.pythonanywhere.com",
                    "github": ""
                },
                {
                    "id": "faf9310a-4e13-4a16-97db-01c462fa7e9d",
                    "host": "squirespace",
                    "displayName": "dayna",
                    "url": "http://aedan.pythonanywhere.com",
                    "github": ""
                },
                {
                    "id": "1d4e8b7c-55a7-42f9-98ad-5dde46b51c72",
                    "host": "squirespace",
                    "displayName": "admin",
                    "url": "http://aedan.pythonanywhere.com",
                    "github": ""
                },
                {
                    "id": "a1116237-86b0-4275-aa95-b92fdff20529",
                    "host": "squirespace",
                    "displayName": "Victoria",
                    "url": "http://aedan.pythonanywhere.com",
                    "github": ""
                },
                {
                    "id": "2a4dc317-fcec-416f-961a-d79c56d8f5dd",
                    "host": "squirespace",
                    "displayName": "ryan",
                    "url": "http://aedan.pythonanywhere.com",
                    "github": ""
                }
            ]







            "content": "This is a post with a comment.",
            "author": {
                "id": "617948f0-1910-4205-b067-d2056818668e",




        GET /api/posts/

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


        User Detail

        Retrieve, update or delete a user instance.

        GET /api/author/617948f0-1910-4205-b067-d2056818668e

        HTTP 200 OK
        Allow: GET, PUT, DELETE, HEAD, OPTIONS
        Content-Type: application/json
        Vary: Accept

        {
            "id": "617948f0-1910-4205-b067-d2056818668e",
            "host": "squirespace",
            "displayName": "daniel",
            "url": "http://aedan.pythonanywhere.com",
            "github": ""
        }


        GET /api/posts/e96e3031-9468-4311-80e7-b8ac22ea1842


        HTTP 200 OK
        Allow: GET, HEAD, OPTIONS
        Content-Type: application/json
        Vary: Accept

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
            "published": "2016-11-24T01:30:33.732000Z",
            "id": "e96e3031-9468-4311-80e7-b8ac22ea1842",
            "visibility": "public"
        }




        GET /api/author/617948f0-1910-4205-b067-d2056818668e/posts

        HTTP 200 OK
        Allow: GET, HEAD, OPTIONS
        Content-Type: application/json
        Vary: Accept

        [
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
        ]


        Users Friends

        GET /api/friends/35/

        HTTP 200 OK
        Allow: GET, HEAD, OPTIONS
        Content-Type: application/json
        Vary: Accept

        {
            "query": "friends",
            "authors": []
        }

#H1 Are These Two Users Friends



        GET /api/friends/33/35/

        HTTP 200 OK
        Allow: GET, HEAD, OPTIONS
        Content-Type: application/json
        Vary: Accept

        {
            "query": "friends",
            "friends": false,
            "authors": [
                "cb7557db-412a-4e95-8dce-432c2aed3098",
                "faf9310a-4e13-4a16-97db-01c462fa7e9d"
            ]
        }

