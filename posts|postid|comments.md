### [GET] http://aedan.pythonanywhere.com/posts/{POST_ID}/comments
Access to a single post with id = {POST_ID} and its comments.


+ Request 

		GET /posts/08a690f1-1a7b-44e9-abf8-d28c84f16713/comments


+ Response 200 (application/json)
	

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
		}