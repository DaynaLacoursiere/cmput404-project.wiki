### [POST] service/friends/<authorid>
Ask a service if anyone in the list is a friend. Needed for foaf calls.


+ Request 

		POST to http://service/friends/<authorid>
		{
			"query":"friends",
			"author":"<authorid>",
			# Array of Author UUIDs
			"authors": [
			    "de305d54-75b4-431b-adb2-eb6b9e546013",
				"ae345d54-75b4-431b-adb2-fb6b9e547891",
				"...",
				"...",
				"..."
		  	]
		}

+ Response 200 (application/json)

		{
			"query":"friends",
		 	"author":"9de17f29c12e8f97bcbbd34cc908f1baba40658e",
		 	# Array of Author UUIDs who are friends
			"authors": [
			    "de305d54-75b4-431b-adb2-eb6b9e546013",
				"ae345d54-75b4-431b-adb2-fb6b9e547891",
				"..."
		  	]
		}
