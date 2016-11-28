### [GET] http://aedan.pythonanywhere.com/posts

Get a list of public posts.


+ Request 

		GET /posts/


+ Response 200 (application/json)

		HTTP 200 OK
		Allow: GET, HEAD, OPTIONS
		Content-Type: application/json
		Vary: Accept

		{
		    "count": "1000",
		    "posts": [
		        {
		            "title": "plz work plz work",
		            "source": "http://aedan.pythonanywhere.com/post/a1fc71f9-7671-431a-b3bb-98f2b1dd0b60",
		            "origin": "http://aedan.pythonanywhere.com/post/a1fc71f9-7671-431a-b3bb-98f2b1dd0b60",
		            "description": "this is a post",
		            "contentType": "text/plain",
		            "content": "plz",
		            "author": {
		                "id": "7e2eec58-8b5d-4cc3-a210-a562ce60cc27",
		                "host": "squirespace",
		                "displayName": "aedan",
		                "url": "http://aedan.pythonanywhere.com",
		                "github": ""
		            },
		            "categories": "none",
		            "count": "0",
		            "size": "0",
		            "next": "0",
		            "comments": [
		                {
		                    "author": {
		                        "id": "7e2eec58-8b5d-4cc3-a210-a562ce60cc27",
		                        "host": "squirespace",
		                        "displayName": "aedan",
		                        "url": "http://aedan.pythonanywhere.com",
		                        "github": ""
		                    },
		                    "comment": "this is a comment",
		                    "contentType": "text/plain",
		                    "published": "2016-11-28T01:33:51.313699Z",
		                    "id": "9296b9d7-bd47-4617-8583-84bff0ea2f11"
		                }
		            ],
		            "published": "2016-11-28T01:33:44.864627Z",
		            "id": "a1fc71f9-7671-431a-b3bb-98f2b1dd0b60",
		            "visibility": "PUBLIC"
		        },
		        {
		            "title": "hoping this post works",
		            "source": "http://aedan.pythonanywhere.com/post/5cb4ec52-3cba-4d5c-ab22-f2a4217310f8",
		            "origin": "http://aedan.pythonanywhere.com/post/5cb4ec52-3cba-4d5c-ab22-f2a4217310f8",
		            "description": "this is a post",
		            "contentType": "text/plain",
		            "content": "plz plz plz plz",
		            "author": {
		                "id": "7e2eec58-8b5d-4cc3-a210-a562ce60cc27",
		                "host": "squirespace",
		                "displayName": "aedan",
		                "url": "http://aedan.pythonanywhere.com",
		                "github": ""
		            },
		            "categories": "none",
		            "count": "0",
		            "size": "0",
		            "next": "0",
		            "comments": [
		                {
		                    "author": {
		                        "id": "7e2eec58-8b5d-4cc3-a210-a562ce60cc27",
		                        "host": "squirespace",
		                        "displayName": "aedan",
		                        "url": "http://aedan.pythonanywhere.com",
		                        "github": ""
		                    },
		                    "comment": "this is another comment on another post",
		                    "contentType": "text/plain",
		                    "published": "2016-11-28T01:34:17.958811Z",
		                    "id": "b1113cb4-7af6-4456-8386-d8c3a91a9d48"
		                },
		                {
		                    "author": {
		                        "id": "46b2ab05-2c27-4b8a-911b-4b86d9ee22a1",
		                        "host": "squirespace",
		                        "displayName": "daniel",
		                        "url": "http://aedan.pythonanywhere.com",
		                        "github": ""
		                    },
		                    "comment": "plz",
		                    "contentType": "text/plain",
		                    "published": "2016-11-28T01:37:58.047867Z",
		                    "id": "00fe6c62-e63d-4a4a-a0e2-ae374e1d3f8f"
		                }
		            ],
		            "published": "2016-11-28T01:34:08.347877Z",
		            "id": "5cb4ec52-3cba-4d5c-ab22-f2a4217310f8",
		            "visibility": "PUBLIC"
		        },
		    ],
		    "next": "nextpage.com",
		    "query": "posts",
		    "size": "10",
		    "previous": "previous"
		}