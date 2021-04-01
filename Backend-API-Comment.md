# Comment

### `/service/author/{AUTHOR_ID}/posts/{POST_ID}/comments/` returns a list of all comments from that post with post_id and post a comment to that post with post_id
- Request Method: GET, POST
- Example Response

```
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
    "comment": "goat post lebron",
    "contentType": "text/markdown",
            "published": comment.published,
            "id": comment.id,      
}
```


