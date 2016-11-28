### [GET] http://service/author/posts
Access to all visible posts to the currently logged in user.


+ Request 

		GET /author/posts

+ Response 200 (application/json)


        {
            "count": 11,
            "posts": [
                {
                    "title": "gfasfd",
                    "source": "http://aedan.pythonanywhere.com/post/8b9cd3b8-3e1a-49f6-a1be-18bfa2880a0f",
                    "origin": "http://aedan.pythonanywhere.com/post/8b9cd3b8-3e1a-49f6-a1be-18bfa2880a0f",
                    "description": "this is a post",
                    "contentType": "text/plain",
                    "content": "asdfgadsfa",
                    "author": {
                        "id": "7e2eec58-8b5d-4cc3-a210-a562ce60cc27",
                        "host": "squirespace",
                        "displayName": "aedan",
                        "url": "http://aedan.pythonanywhere.com",
                        "github": ""
                    },
                    "categories": "none",
                    "count": "0",
                    "size": "0",
                    "next": "0",
                    "comments": [],
                    "published": "2016-11-28T23:29:20.181000Z",
                    "id": "8b9cd3b8-3e1a-49f6-a1be-18bfa2880a0f",
                    "visibility": "PUBLIC"
                },
                {
                    "title": "dfsasd",
                    "source": "http://aedan.pythonanywhere.com/post/bd04c825-c3ac-421b-9bf1-4a07333b2303",
                    "origin": "http://aedan.pythonanywhere.com/post/bd04c825-c3ac-421b-9bf1-4a07333b2303",
                    "description": "this is a post",
                    "contentType": "text/plain",
                    "content": "asdfdsafas",
                    "author": {
                        "id": "7e2eec58-8b5d-4cc3-a210-a562ce60cc27",
                        "host": "squirespace",
                        "displayName": "aedan",
                        "url": "http://aedan.pythonanywhere.com",
                        "github": ""
                    },
                    "categories": "none",
                    "count": "0",
                    "size": "0",
                    "next": "0",
                    "comments": [],
                    "published": "2016-11-28T23:29:25.996000Z",
                    "id": "bd04c825-c3ac-421b-9bf1-4a07333b2303",
                    "visibility": "PUBLIC"
                }
            ],
            "next": "nextpage.com",
            "query": "posts",
            "size": "10",
            "previous": "previous"
        }