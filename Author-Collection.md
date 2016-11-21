Get:
 + Endpoint author

Get a list of authors


 + Endpoint author/3

View author 3




To get a JSON list of all users, make a get request to api/author/ ie. curl http://127.0.0.1:8000/api/author/

To get a specific user's JSON, make a get request to api/user ie. curl http://127.0.0.1:8000/api/author/2

To add user, POST JSON to api/users/ ie. curl -X POST http://127.0.0.1:8000/api/author/ -d '{"username":"xxz", "email":"xx@x.ca"}' -H "Content-Type: application/json"

