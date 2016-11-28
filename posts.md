### [GET] http://aedan.pythonanywhere.com/posts

Get a list of public posts. Pagination is not implemented and placeholders are used for page counts.


+ Request 

		GET /posts/


+ Response 200 (application/json)

		HTTP 200 OK
		Allow: GET, HEAD, OPTIONS
		Content-Type: application/json
		Vary: Accept

		{
		"count": "1000",
		"posts": [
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
		        "comments": [],
		        "published": "2016-11-28T05:04:22.677611Z",
		        "id": "08a690f1-1a7b-44e9-abf8-d28c84f16713",
		        "visibility": "PUBLIC"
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
		],
		"next": "nextpage.com",
		"query": "posts",
		"size": "10",
		"previous": "previous"
		}