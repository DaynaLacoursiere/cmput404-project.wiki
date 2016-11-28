### [POST] to http://service/friendrequest

to make a friend request, POST to http://service/friendrequest

+ Request (application/json)

		{
			"query":"friendrequest",
			"author": {
				# UUID
				"id":"de305d54-75b4-431b-adb2-eb6b9e546013",
				"host":"http://127.0.0.1:5454/",
				"displayName":"Greg Johnson"
			},
			"friend": {
				# UUID
				"id":"de305d54-75b4-431b-adb2-eb6b9e637281",
				"host":"http://127.0.0.1:5454/",
				"displayName":"Lara Croft",
				"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e"
			}
		}

to unfriend simply do it locally