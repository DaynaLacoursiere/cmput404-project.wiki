#Squirespace Endpoints

##[/posts/](https://github.com/DaynaLacoursiere/cmput404-project/wiki/posts)  

List all public posts.

http://aedan.pythonanywhere.com/posts


##[/posts/{POST_ID}](https://github.com/DaynaLacoursiere/cmput404-project/wiki/posts%7Cpostid)  

Access to a single post with id = {POST_ID}

http://aedan.pythonanywhere.com/posts/08a690f1-1a7b-44e9-abf8-d28c84f16713

##[/posts/{POST_ID}/comments](https://github.com/DaynaLacoursiere/cmput404-project/wiki/posts%7Cpostid%7Ccomments)  

Access to a single post with id = {POST_ID} and its comments

http://aedan.pythonanywhere.com/posts/08a690f1-1a7b-44e9-abf8-d28c84f16713

##[/author/{AUTHOR_ID}](https://github.com/DaynaLacoursiere/cmput404-project/wiki/author%7Cauthorid)  

View profile of an author.

http://aedan.pythonanywhere.com/author/7e2eec58-8b5d-4cc3-a210-a562ce60cc27

##[/author/{AUTHOR_ID}/posts](https://github.com/DaynaLacoursiere/cmput404-project/wiki/author%7Cauthorid%7Cposts)  

Access to all visible posts written by an author.

http://aedan.pythonanywhere.com/author/7e2eec58-8b5d-4cc3-a210-a562ce60cc27/posts

##[/author/posts](https://github.com/DaynaLacoursiere/cmput404-project/wiki/author%7Cposts)  

Access to all visible posts to the currently logged in user.

http://aedan.pythonanywhere.com/author/posts




Pagination and some serializer fields are not implemented. Placeholder values are used.

#Squirespace Endpoints (Basic Auth, endpoints prefixed with api/)

##Implemented 

###Authors Collection

http://127.0.0.1:8000/api/author/cb7557db-412a-4e95-8dce-432c2aed3098/posts

http://127.0.0.1:8000/api/author/posts  posts that are visible to the currently authenticated user

http://127.0.0.1:8000/api/author/cb7557db-412a-4e95-8dce-432c2aed3098

http://127.0.0.1:8000/api/author/    all users (not in ExampleJSON)


###Friends Collection

http://127.0.0.1:8000/api/friends/35/   id instead of uuid

http://127.0.0.1:8000/api/friends/35/31/

###Posts Collection

http://127.0.0.1:8000/api/posts/  

http://127.0.0.1:8000/api/posts/789f5958-e0e1-4a66-93b2-596562e98c56

http://127.0.0.1:8000/api/posts/789f5958-e0e1-4a66-93b2-596562e98c56/comments

##Unimplemented

[POST] http://127.0.0.1:8000/api/posts/789f5958-e0e1-4a66-93b2-596562e98c56/comments  add a comment to a post on Squirespace

POST to http://service/friends/<authorid> # ask a service if anyone in the list is a friend

to make a friend request, POST to http://service/friendrequest




