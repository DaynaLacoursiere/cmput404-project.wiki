Get:
 + Endpoint author

Get a list of authors


 + Endpoint author/3

View author 3




To get a JSON list of all users, make a get request to api/author/ ie. curl http://127.0.0.1:8000/api/author/

To get a specific user's JSON, make a get request to api/user ie. curl http://127.0.0.1:8000/api/author/2

To add user, POST JSON to api/users/ ie. curl -X POST http://127.0.0.1:8000/api/author/ -d '{"username":"xxz", "email":"xx@x.ca"}' -H "Content-Type: application/json"

### [GET] http://service/author/{AuthorID}<authorid>

Profile API calls
Enables viewing of foreign author's profiles

+ Request (application/json)

		GET /api/author/617948f0-1910-4205-b067-d2056818668e

+ Response (application/json)
	
		{
		    "id": "617948f0-1910-4205-b067-d2056818668e",
		    "host": "squirespace",
		    "displayName": "daniel",
		    "url": "http://aedan.pythonanywhere.com",
		    "github": ""
		}


### [GET] http://service/author/posts

Get posts visible to the current author.

curl http://127.0.0.1:8000/api/author/posts


+ Request (application/json)

Get service/author/{AuthorID}/posts


+ Response 200 (application/json)





### [GET] http://service/author/{AUTHOR_ID}/posts

List all Visible Posts by an Author
curl http://127.0.0.1:8000/api/author/{authorid}/posts


+ Request (application/json)

		GET /api/author/617948f0-1910-4205-b067-d2056818668e/posts


+ Response 200 (application/json)
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

		[
		    {
		        "id": "6bd934d8-c531-4a25-ab85-baf582083774",
		        "title": "dsopel has a new PushEvent.",
		        "source": "squirespace",
		        "origin": "squirespace",
		        "description": "this is a post",
		        "contentType": "text/plain",
		        "author": {
		            "id": "617948f0-1910-4205-b067-d2056818668e",
		            "host": "squirespace",
		            "displayName": "daniel",
		            "url": "http://aedan.pythonanywhere.com",
		            "github": ""
		        },
		        "content": "dsopel pushed 1 commit(s) to DaynaLacoursiere/cmput404-project.",
		        "comments": []
		    }
		]