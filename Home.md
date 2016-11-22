
# SquireSpace

You can view the api in the browser by running server and going to localhost/api/{endpoint}

[Hindle API Spec] (https://github.com/abramhindle/CMPUT404-project-socialdistribution/blob/master/example-article.json)

Endpoints not prefixed yet - use service/api instead of service


Partially Implemented Endpoints:


http://127.0.0.1:8000/api/posts/3/comments

http://127.0.0.1:8000/api/posts/

http://127.0.0.1:8000/api/author/2

http://127.0.0.1:8000/api/posts/{POST_ID}/comments

Unimplemented Endpoints:

http://127.0.0.1:8000/api/{authorID}/posts _(I don't think this is one of them...)_

http://127.0.0.1:8000/api/friends/{authorid}

http://127.0.0.1:8000/api/friends/{authorid1}/{authorid2}

http://127.0.0.1:8000/api/friends/{authorid} [POST]

http://127.0.0.1:8000/api/friendrequest  [POST]

http://127.0.0.1:8000/api/author/posts _(Also, what would this be? All posts?)_

http://127.0.0.1:8000/api/author/{AuthorID}/posts

http://127.0.0.1:8000/api/posts/{POST_ID}/comments [POST]

Implemented Endpoints not in ExampleJSON

http://127.0.0.1:8000/api/author/