### GET http://service/friends/<authorid>[GET]

		a reponse if friends or not
	+ Request (application/json)
		ask a service GET http://service/friends/<authorid>
	+ Response 201 (application/json)
		{
			"query":"friends",
			# Array of Author UUIDs
			"authors":[
				"de305d54-75b4-431b-adb2-eb6b9e546013",
				"ae345d54-75b4-431b-adb2-fb6b9e547891"
			]
		}

		
### GET http://service/friends/<authorid1>/<authorid2>[GET]

		# Ask if 2 authors are friends
	+ Request (application/json)
		# GET http://service/friends/<authorid1>/<authorid2>
		# where authorid1 = de305d54-75b4-431b-adb2-eb6b9e546013
		# where authorid2 = ae345d54-75b4-431b-adb2-fb6b9e547891
	+ Response 201 (application/json)
		{	"query":"friends",
				# Array of Author UUIDs
				"authors":[
					"de305d54-75b4-431b-adb2-eb6b9e546013",
					"ae345d54-75b4-431b-adb2-fb6b9e547891"
				],
				# boolean true or false
				"friends": true
		}

### POST to http://service/friends/<authorid>
		# ask a service if anyone in the list is a friend
	+ Request (application/json)		
		# POST to http://service/friends/<authorid>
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

	+ Response 201 (application/json)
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

		# This is needed for FOAF calls, it asks the other server to decide to send us a
		# post or not based on friends.
		# one of Greg's friends has to be be LARA's friend

		# Here GREG tries to get a post from LARA that's marked as FOAF visibility
		# the server will query greg's server to ensure that he is friends with 7de and 11c
		# then it will get the users from its own server and see if they are friends of Lara
		# Then it will go to at least 1 of these friend's servers and verify that they are friends of Greg
		# once it is verified via the 3 hosts that Greg is a friend, then greg will get the data for lara's post
		# POST to http://service/posts/{POST_ID} , sending the body
		{
			"query":"getPost",
			"postid":"{POST_ID}",
			"url":"http://service/posts/{POST_ID}",
			"author":{ # requestor
				# UUID
				"id":"de305d54-75b4-431b-adb2-eb6b9e546013",
				"host":"http://127.0.0.1:5454/",
				"displayName":"Greg Johnson",
				# url to the authors information
				"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
				# HATEOS
				"github": "http://github.com/gjohnson"
			},
			# friends of author
			"friends":[
				"7deee0684811f22b384ccb5991b2ca7e78abacde",
				"11c3783f15f7ade03430303573098f0d4d20797b",
			]
		}
		# then this returns with the generic GET http://service/posts/{POST_ID}


### POST to http://service/friendrequest
		# to make a friend request, POST to http://service/friendrequest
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

		# to unfriend simply do it locally
