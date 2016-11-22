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

GET http://service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e



+ Response (application/json)
	
     {
  	"id":"9de17f29c12e8f97bcbbd34cc908f1baba40658e",
  	"host":"http://127.0.0.1:5454/",
 	 "displayName":"Lara",
 	 "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
  	"friends": [
 	   {
 	     "id":"8d919f29c12e8f97bcbbd34cc908f19ab9496989",
 	     "host":"http://127.0.0.1:5454/",
 	     "displayName":"Greg",
  	    "url": "http://127.0.0.1:5454/author/8d919f29c12e8f97bcbbd34cc908f19ab9496989"
	    }
 	 ],

	  # Optional attributes
 	 "githubUsername": "lara",
 	 "firstName": "Lara",
	  "lastName": "Smith",
	  "email": "lara@lara.com",
 	 "bio": "Hi, I'm Lara"
	}


### [GET] http://service/author/posts

Get posts visible to the current author.

curl http://127.0.0.1:8000/api/author/posts


+ Request (application/json)

Get service/author/{AuthorID}/posts


+ Response 201 (application/json)





### [GET] http://service/author/{AUTHOR_ID}/posts

List all Visible Posts by an Author
curl http://127.0.0.1:8000/api/author/{authorid}/posts


+ Request (application/json)

service/author/{AUTHOR_ID}/posts


+ Response 201 (application/json)
