### [GET] service/friends/{authorid}

Are These Two Users Friends? Returns answer in friends field.


+ Request 

		GET /friends/57a9c3ce-122e-4906-9a2f-dd33e2041296/34177845-4c5d-4c9c-a05e-b2ce098ad500/

+ Response 200 (application/json)

		HTTP 200 OK
		Allow: GET, HEAD, OPTIONS
		Content-Type: application/json
		Vary: Accept

		{
		    "query": "friends",
		    "friends": false,
		    "authors": [
		        "57a9c3ce-122e-4906-9a2f-dd33e2041296",
		        "34177845-4c5d-4c9c-a05e-b2ce098ad500"
		    ]
		}