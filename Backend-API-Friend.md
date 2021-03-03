# Friend & Follower
#### ``/service/author/{AUTHOR_ID}/followers/``  to retrieve a list of authors who are their followers (requires logged in)
- Request method: GET
- example response:
```
{
    "type": "post",
    "title": "goat post lebron",
    "id": "ec46af16-4a8c-403e-91c7-e6a6860bbcc6",
    "source": "localhost:8000/some_random_source",
    "origin": "local host:9900",
    "description": "aruso is the goat",
    "contentType": "text/plain",
    "content": "first post with new API",
    "author": {
        "type": "author",
        "id": "d1df0f23-cd4f-4875-b79b-dca706093b89",
        "host": "http://localhost:8000/",
        "displayName": "goatjames",
        "url": "somerandomUrl for now",
        "github": ""
    },
    "categories": [
        "fitness,",
        "travel,",
        "compscience"
    ],
    "count": 2,
    "comments": [
        {
            "type": "comment",
            "author": {
                "type": "author",
                "id": "d1df0f23-cd4f-4875-b79b-dca706093b89",
                "host": "http://localhost:8000/",
                "displayName": "goatjames",
                "url": "somerandomUrl for now",
                "github": ""
            },
            "comment": "nice weather",
            "contentType": "text/markdown",
            "published": "2021-03-03T00:23:11.783Z",
            "id": "fe7ffefe-0920-4728-aec2-4ad123272f12"
        },
        {
            "type": "comment",
            "author": {
                "type": "author",
                "id": "d1df0f23-cd4f-4875-b79b-dca706093b89",
                "host": "http://localhost:8000/",
                "displayName": "goatjames",
                "url": "somerandomUrl for now",
                "github": ""
            },
            "comment": "what's good bro",
            "contentType": "text/markdown",
            "published": "2021-03-03T00:22:55.689Z",
            "id": "fe7ffefe-0920-4728-aec2-4ad123272f11"
        }
    ],
    "published": "2021-03-03T00:16:35.719Z",
    "visibility": "PUBLIC",
    "unlisted": "false"
}
```
- response status code:
  * 200: OK
  * 404: no followers found or incorrect id of author
***
#### ``/service/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID}/``  to remove a follower/friend, add a follower/friend, or check if is follower (requires logged in)
- Request method: PUT, DELETE, GET
- Note: 
  * if {FOREIGN_AUTHOR_ID} already followed {AUTHOR_ID}, PUT will be equivalent to {AUTHOR_ID} befriend and follow {FOREIGN_AUTHOR_ID}
  * if {AUTHOR_ID} and {FOREIGN_AUTHOR_ID} are friend, DELETE will be equivalent to {AUTHOR_ID} unfriend and unfollow {FOREIGN_AUTHOR_ID}   
- example response:
```
{
    "message": "success",
}
```
- response status code:
  * 200: success, added as friends and followers
  * 200: unfollow and unfriend success
  * 200: success
  * 200: unfollow success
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
    "type": "friend",      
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
#### ``/service/author/{AUTHOR_ID}/friends/{FOREIGN_AUTHOR_ID}/``  to check if is friend (requires logged in)
- Request method: GET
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
#### ``/service/author/{AUTHOR_ID}/nonfollowers/``  to retrieve a list of authors who are not their followers or friends (requires logged in)
- Request method: GET
- example response:
```
{
    # type of item in the items
    "type": "nonfollower",      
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
  * 404: no non-followers found 
  * 405: method not allowed
***
