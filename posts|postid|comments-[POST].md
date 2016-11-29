### [POST] http://service/posts/{POST_ID}/comments

Creates a comment with the request data.

+ Curl Request (application/json)

        curl --user aedan:wordpass -X POST http://127.0.0.1:8000/posts/49953975-b4b1-43d2-aadd-36cb5b4c7d88/comments  -H "Content-Type: application/json"    
        -d

        {
            "query": "addComment",
            "post":"http://whereitcamefrom.com/posts/zzzzz",
            "comments":{
                "author":{

                   "id":"742a844d-4acf-4706-a13e-f66c35fec2a0",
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

+ Rest Framework Api Request (enter in form at service/posts/49953975-b4b1-43d2-aadd-36cb5b4c7d88/comments)

        {
            "query": "addComment",
            "post":"http://whereitcamefrom.com/posts/zzzzz",
            "comments":{
                "author":{

                   "id":"742a844d-4acf-4706-a13e-f66c35fec2a0",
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
