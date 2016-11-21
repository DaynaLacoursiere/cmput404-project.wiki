# Posts Collection

Get:
 + Endpoint posts/3/comments

View comments of the post with id 3


 + Endpoint posts/3

View post 3


 + Endpoint posts

View all posts






Not Yet Implemented to Spec

### List All Posts [GET]
curl http://127.0.0.1:8000/api/posts



+ Response 200 (application/json)

        [
            {
                "count": "1000",
                "size": "50",
                "next": "http://service/author/posts?page=5",
                "previous": "http://service/author/posts?page=3",
			"posts":[
				{
					# title of a post
					"title":"A post title about a post about web dev",
					# where did you get this post from?
					"source":"http://lastplaceigotthisfrom.com/post/yyyyy",
					# where is it actually from
					"origin":"http://whereitcamefrom.com/post/zzzzz",
					# a brief description of the post
					"description":"This post discusses stuff -- brief",
					# The content type of the post
					# assume either
					# text/x-markdown
					# text/plain
					# for HTML you will want to strip tags before displaying
					"contentType":"text/plain",
					"content":"Þā wæs on burgum Bēowulf Scyldinga, lēof lēod-cyning, longe þrāge folcum gefrǣge (fæder ellor hwearf, aldor of earde), oð þæt him eft onwōc hēah Healfdene; hēold þenden lifde, gamol and gūð-rēow, glæde Scyldingas. Þǣm fēower bearn forð-gerīmed in worold wōcun, weoroda rǣswan, Heorogār and Hrōðgār and Hālga til; hȳrde ic, þat Elan cwēn Ongenþēowes wæs Heaðoscilfinges heals-gebedde. Þā wæs Hrōðgāre here-spēd gyfen, wīges weorð-mynd, þæt him his wine-māgas georne hȳrdon, oð þæt sēo geogoð gewēox, mago-driht micel. Him on mōd bearn, þæt heal-reced hātan wolde, medo-ærn micel men gewyrcean, þone yldo bearn ǣfre gefrūnon, and þǣr on innan eall gedǣlan geongum and ealdum, swylc him god sealde, būton folc-scare and feorum gumena. Þā ic wīde gefrægn weorc gebannan manigre mǣgðe geond þisne middan-geard, folc-stede frætwan. Him on fyrste gelomp ǣdre mid yldum, þæt hit wearð eal gearo, heal-ærna mǣst; scōp him Heort naman, sē þe his wordes geweald wīde hæfde. Hē bēot ne ālēh, bēagas dǣlde, sinc æt symle. Sele hlīfade hēah and horn-gēap: heaðo-wylma bād, lāðan līges; ne wæs hit lenge þā gēn þæt se ecg-hete āðum-swerian 85 æfter wæl-nīðe wæcnan scolde. Þā se ellen-gǣst earfoðlīce þrāge geþolode, sē þe in þȳstrum bād, þæt hē dōgora gehwām drēam gehȳrde hlūdne in healle; þǣr wæs hearpan swēg, swutol sang scopes. Sægde sē þe cūðe frum-sceaft fīra feorran reccan",
					# the author has an ID where by authors can be disambiguated 
					"author":{
						# ID of the Author (UUID) http://en.wikipedia.org/wiki/Universally_unique_identifier
						"id":"de305d54-75b4-431b-adb2-eb6b9e546013",
						# the home host of the author
						"host":"http://127.0.0.1:5454/",
						# the display name of the author
						"displayName":"Lara Croft",
						# url to the authors information
						"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
						# HATEOS url for Github API
						"github": "http://github.com/laracroft"
					},
					# categories this post fits into (a list of strings
					"categories":["web","tutorial"],
					# comments about the post
					# return a maximum number of comments
					# total number of comments for this post
					"count": 1023,
					# page size
					"size": 50,
					# the first page of comments
					"next": "http://service/posts/{post_id}/comments",
					# You should return ~ 5 comments per post.
					# should be sorted newest(first) to oldest(last) 
					"comments":[
						{
							"author":{
								# ID of the Author (UUID)
								"id":"de305d54-75b4-431b-adb2-eb6b9e546013",
								"host":"http://127.0.0.1:5454/",
								"displayName":"Greg Johnson",
								# url to the authors information
								"url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
								# HATEOS url for Github API
								"github": "http://github.com/gjohnson"
							},
							"comment":"Sick Olde English",
							"contentType":"text/x-markdown",
							# ISO 8601 TIMESTAMP
							"published":"2015-03-09T13:07:04+00:00",
							# ID of the Comment (UUID)
							"id":"de305d54-75b4-431b-adb2-eb6b9e546013"
						}
		]
