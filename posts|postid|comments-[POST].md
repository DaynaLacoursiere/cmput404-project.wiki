### [POST] http://service/posts/{POST_ID}/comments

Creates a comment to a post on Squirespace.

+ Api Request (enter in Rest Framework form at service/posts/49953975-b4b1-43d2-aadd-36cb5b4c7d88/comments)

        {
            "query": "addComment",
            "post":"http://whereitcamefrom.com/posts/zzzzz",
            "comments":{
                "author":{

                   "id":"57a29b30-4a12-4bdf-963d-e65b83ba47ad",
                   "host":"http://127.0.0.1:5454/",
                   "displayName":"Greg Johnson",

                   "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",

                   "github": "http://github.com/gjohnson"
               },
               "comment":"Sick Olde English",
               "contentType":"text/x-markdown",

               "published":"2015-03-09T13:07:04+00:00",

               "guid":"de305d54-75b4-431b-adb2-eb6b9e546013"
            }
        } 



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
