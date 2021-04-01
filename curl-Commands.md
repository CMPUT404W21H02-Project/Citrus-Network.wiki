# curl commands
### get all public posts
```
curl -H "Authorization:Basic $(echo -n CitrusNetwork:oranges | base64)" -v https://citrusnetwork.herokuapp.com/public-posts/
```

### get all authors
```
curl -H "Authorization:Basic $(echo -n CitrusNetwork:oranges | base64)" -v https://citrusnetwork.herokuapp.com/service/authors/
```