### [POST] http://service/posts/{POST_ID}/comments
+ Request (application/json)

		Post services/posts/{PostID}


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
