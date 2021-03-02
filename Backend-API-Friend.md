# Friend & Follower
#### ``/service/author/{AUTHOR_ID}/followers/``  to retrieve a list of authors who are their followers (requires logged in)
- Request method: GET
- example response:
```
{
    # type of item in the items
    "type": "followers",      
    # list of followers
    "items":[
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
            "displayName":"Greg Johnson",
            "github": "http://github.com/gjohnson"
        },
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "displayName":"Lara Croft",
            "github": "http://github.com/laracroft"
        }
    ]
}
```
- response status code:
  * 200: OK
  * 404: no followers found or incorrect id of author
***
#### ``/service/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}/``  to remove a follower, add a follower, or check if is follower (requires logged in)
- Request method: PUT, DELETE, GET
- example response:
```
{
    "message": "success",
}
```
- response status code:
  * 200: success
  * 404: author has no followers or incorrect id of author
  * 404: foreign id is not a follower
  * 404: invalid foreign id
  * 405: method not allowed
  * 400: author id and foreign author id are the same
***
#### ``/service/author/{AUTHOR_ID}/friends/``  to retrieve a list of authors who are their friends (requires logged in)
- Request method: GET
- example response:
```
{
    # type of item in the items
    "type": "friends",      
    # list of friends
    "items":[
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
            "displayName":"Greg Johnson",
            "github": "http://github.com/gjohnson"
        },
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "displayName":"Lara Croft",
            "github": "http://github.com/laracroft"
        }
    ]
}
```
- response status code:
  * 200: OK
  * 404: no followers found or incorrect id of author
  * 405: method not allowed
***
#### ``/service/author/{AUTHOR_ID}/friends/{FOREIGN_AUTHOR_ID}/``  to remove a friend, or check if is friend (requires logged in)
- Request method: DELETE, GET
- example response:
```
{
    # type of item in the items
    "message": "success",      
}
```
- response status code:
  * 200: success
  * 404: author has no friends or incorrect id of author
  * 404: foreign id is not a follower
  * 404: invalid foreign id
  * 405: method not allowed
  * 400: author id and foreign author id are the same
***