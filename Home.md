#Squirespace Endpoints 

##[/author](https://github.com/DaynaLacoursiere/cmput404-project/wiki/author)  

Get a list of users

http://aedan.pythonanywhere.com/author/

##[/author/posts](https://github.com/DaynaLacoursiere/cmput404-project/wiki/author%7Cposts)  

Access to all visible posts to the currently logged in user.

http://aedan.pythonanywhere.com/author/posts

##[/author/{AUTHOR_ID}](https://github.com/DaynaLacoursiere/cmput404-project/wiki/author%7Cauthorid)  

View profile of an author.

http://aedan.pythonanywhere.com/author/7e2eec58-8b5d-4cc3-a210-a562ce60cc27

##[/author/{AUTHOR_ID}/posts](https://github.com/DaynaLacoursiere/cmput404-project/wiki/author%7Cauthorid%7Cposts)  

Access to all visible posts written by an author.

http://aedan.pythonanywhere.com/author/7e2eec58-8b5d-4cc3-a210-a562ce60cc27/posts


##[/posts/](https://github.com/DaynaLacoursiere/cmput404-project/wiki/posts)  

List all public posts.

http://aedan.pythonanywhere.com/posts


##[/posts/{POST_ID}](https://github.com/DaynaLacoursiere/cmput404-project/wiki/posts%7Cpostid)  

Access to a single post with id = {POST_ID}

http://aedan.pythonanywhere.com/posts/08a690f1-1a7b-44e9-abf8-d28c84f16713

##[/posts/{POST_ID}/comments](https://github.com/DaynaLacoursiere/cmput404-project/wiki/posts%7Cpostid%7Ccomments)  

Access to a single post with id = {POST_ID} and its comments

http://aedan.pythonanywhere.com/posts/08a690f1-1a7b-44e9-abf8-d28c84f16713


##[/posts/{POST_ID}/comments](https://github.com/DaynaLacoursiere/cmput404-project/wiki/posts%7Cpostid%7Ccomments)  

Access to a single post with id = {POST_ID} and its comments

http://aedan.pythonanywhere.com/posts/08a690f1-1a7b-44e9-abf8-d28c84f16713


##[/friends/{authorid}](https://github.com/DaynaLacoursiere/cmput404-project/wiki/friends%7Cauthorid)  

Get an array of an author's friends.

http://aedan.pythonanywhere.com/friends/57a9c3ce-122e-4906-9a2f-dd33e2041296

##[/friends/{authorid}/{authorid}](https://github.com/DaynaLacoursiere/cmput404-project/wiki/friends%7Cauthorid%7Cauthorid)  

Are these two users friends? Returns answer in friends field.

http://aedan.pythonanywhere.com/friends/57a9c3ce-122e-4906-9a2f-dd33e2041296/34177845-4c5d-4c9c-a05e-b2ce098ad500/



##[[POST]/friendrequest](https://github.com/DaynaLacoursiere/cmput404-project/wiki/friendrequest-%5BPOST%5D)  

make a friend request

##[[POST]/posts/{post_id}/comments](https://github.com/DaynaLacoursiere/cmput404-project/wiki/posts%7Cpostid%7Ccomments-%5BPOST%5D)  

add a comment to a post on Squirespace


##[[POST]/friends/<authorid>](https://github.com/DaynaLacoursiere/cmput404-project/wiki/friends%7Cauthorid-%5BPOST%5D)  

Ask a service if anyone in the list is a friend. Needed for foaf calls.

#Basic Authentication is Used

Unauthorized Response:

		HTTP 401 Unauthorized
		Allow: GET, HEAD, OPTIONS
		Content-Type: application/json
		Vary: Accept
		WWW-Authenticate: Basic realm="api"

		{
		    "detail": "Authentication credentials were not provided."
		}


#Example [POST] Curl

		curl --user aedan:password -X POST http://127.0.0.1:8000/posts/49953975-b4b1-43d2-aadd-36cb5b4c7d88/comments -d '{"comment":"xxz2"}' -H "Content-Type: application/json"    
