### [GET] service/posts/08a690f1-1a7b-44e9-abf8-d28c84f16713
Access to a single post with id = {POST_ID}


+ Request 

		GET /posts/08a690f1-1a7b-44e9-abf8-d28c84f16713


+ Response 200 (application/json)
	
		HTTP 200 OK
		Allow: GET, HEAD, OPTIONS
		Content-Type: application/json
		Vary: Accept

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
		    "published": "2016-11-28T05:04:22.677611Z",
		    "id": "08a690f1-1a7b-44e9-abf8-d28c84f16713",
		    "visibility": "PUBLIC"
		}