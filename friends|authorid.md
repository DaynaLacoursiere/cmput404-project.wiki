### [GET] service/friends/{authorid}
Get an array of an author's friends.


+ Request 

		GET /friends/57a9c3ce-122e-4906-9a2f-dd33e2041296/34177845-4c5d-4c9c-a05e-b2ce098ad500/

+ Response 200 (application/json)

		HTTP 200 OK
		Allow: GET, HEAD, OPTIONS
		Content-Type: application/json
		Vary: Accept

		{
		    "query":"friends",
		    "authors":[
		        "de305d54-75b4-431b-adb2-eb6b9e546013",
		        "ae345d54-75b4-431b-adb2-fb6b9e547891"
		    ]
		}