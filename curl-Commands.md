# curl commands
### get all public posts
```
curl 'http://127.0.0.1:8000/public-posts/' -H 'Referer: https://cmput-404-socialdistribution.herokuapp.com/' -H "Authorization:Basic $(echo -n CitrusNetwork:oranges | base64)"
```

### get all authors
```
curl 'http://127.0.0.1:8000/service/authors/' -H 'Referer: https://cmput-404-socialdistribution.herokuapp.com/' -H "Authorization:Basic $(echo -n CitrusNetwork:oranges | base64)"
```