Get:
 + Endpoint posts/3/comments

View comments of the post with id 3


 + Endpoint posts/3

View post 3


 + Endpoint posts

View all posts


### List Posts Visible to Current Author [GET]
curl http://127.0.0.1:8000/api/author/posts


+ Request (application/json)

Get services/author/posts


+ Response 201 (application/json)



### List All Posts marked Public [GET]
curl http://127.0.0.1:8000/api/posts

+ Request (application/json)

Get services/posts


+ Response 201 (application/json)

        [
            {
                "count": "1000",
                "size": "50",
                "next": "http://service/author/posts?page=5",
                "previous": "http://service/author/posts?page=3",
			"posts":[
				{
					"id":"id",
					"title":"A post title about a post about web dev",
					"source":"http://lastplaceigotthisfrom.com/post/yyyyy",
					"origin":"http://whereitcamefrom.com/post/zzzzz",
					"description":"This post discusses stuff -- brief",
					"contentType":"text/plain",
					"content":"content",
					"author":{
						"id":"de305d54-75b4-431b-adb2-eb6b9e546013",
						"host":"http://127.0.0.1:5454/",
						"displayName":"Lara Croft",
						"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
						"github": "http://github.com/laracroft"
					},
					"categories":["web","tutorial"]
					"count": 1023,
					"size": 50,
					"next": "http://service/posts/{post_id}/comments", 
					"comments":[
						{
							"author":{
								"id":"de305d54-75b4-431b-adb2-eb6b9e546013",
								"host":"http://127.0.0.1:5454/",
								"displayName":"Greg Johnson",
								"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
								"github": "http://github.com/gjohnson"
							},
							"comment":"Sick Olde English",
							"contentType":"text/x-markdown",
							"published":"2015-03-09T13:07:04+00:00",
							"id":"de305d54-75b4-431b-adb2-eb6b9e546013"
						}
		]



+ Response 201 (application/json)

### List a Single Post [GET]
curl http://127.0.0.1:8000/api/author/{AUTHOR_ID}/posts


+ Request (application/json)

Get service/author/{AUTHOR_ID}/posts


+ Response 201 (application/json)







### List all Visible Posts by an Author[GET]
curl http://127.0.0.1:8000/api/author/posts


+ Request (application/json)

service/author/{AUTHOR_ID}/posts


+ Response 201 (application/json)

### List a Single Post [GET]
curl http://127.0.0.1:8000/api/posts/3


+ Request (application/json)

Get services/posts/{PostID}


+ Response 201 (application/json)



