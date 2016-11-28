### [GET] http://service/author/posts
Access to all visible posts to the currently logged in user.


+ Request 

		GET /author/posts

+ Response 200 (application/json)

		HTTP 200 OK
		Allow: GET, HEAD, OPTIONS
		Content-Type: application/json
		Vary: Accept

		[
		    {
		        "title": "PUBLIC test post",
		        "source": "http://aedan.pythonanywhere.com/post/08a690f1-1a7b-44e9-abf8-d28c84f16713",
		        "origin": "http://aedan.pythonanywhere.com/post/08a690f1-1a7b-44e9-abf8-d28c84f16713",
		        "description": "this is a post",
		        "contentType": "text/plain",
		        "content": "test text",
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
		        "comments": [
		            {
		                "author": {
		                    "id": "7e2eec58-8b5d-4cc3-a210-a562ce60cc27",
		                    "host": "squirespace",
		                    "displayName": "aedan",
		                    "url": "http://aedan.pythonanywhere.com",
		                    "github": ""
		                },
		                "comment": "test comment",
		                "contentType": "text/plain",
		                "published": "2016-11-28T05:17:41.880924Z",
		                "id": "2a8ff932-5bdb-48ba-ae18-5cfe20776ba3"
		            }
		        ],
		        "published": "2016-11-28T05:04:22.677611Z",
		        "id": "08a690f1-1a7b-44e9-abf8-d28c84f16713",
		        "visibility": "PUBLIC"
		    },
		    {
		        "title": "Private to FOAF",
		        "source": "http://aedan.pythonanywhere.com/post/f53c4c58-e74d-4812-9409-2f6c10c84b05",
		        "origin": "http://aedan.pythonanywhere.com/post/f53c4c58-e74d-4812-9409-2f6c10c84b05",
		        "description": "this is a post",
		        "contentType": "text/plain",
		        "content": "test text",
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
		        "published": "2016-11-28T05:04:43.363272Z",
		        "id": "f53c4c58-e74d-4812-9409-2f6c10c84b05",
		        "visibility": "FOAF"
		    },
		    {
		        "title": "Hello",
		        "source": "http://aedan.pythonanywhere.com/post/91a1844c-a7b0-4c08-aa6e-bdbb963639b6",
		        "origin": "http://aedan.pythonanywhere.com/post/91a1844c-a7b0-4c08-aa6e-bdbb963639b6",
		        "description": "this is a post",
		        "contentType": "text/plain",
		        "content": "text",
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
		        "published": "2016-11-28T05:05:59.607477Z",
		        "id": "91a1844c-a7b0-4c08-aa6e-bdbb963639b6",
		        "visibility": "PUBLIC"
		    }
		]