### [POST] http://service/posts/{POST_ID}/comments

Doesn't parse the request. Instead creates a comment with the request data.

+ Request (application/json)

		curl --user aedan:wordpass -X POST http://127.0.0.1:8000/posts/49953975-b4b1-43d2-aadd-36cb5b4c7d88/comments -d '{"comment":"xxzff"}' -H "Content-Type: application/json"    



+ Response 200 OK (application/json)

    	{
	    "query": "addComment",
            "success":true,
            "message":"Comment Added"
    	}

+ Response 403 Forbidden (application/json)

    	{
	    "query": "addComment",
            "success":false,
            "message":"Comment Added"
    	}
