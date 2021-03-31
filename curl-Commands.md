curl
```
curl -H "Authorization:Basic $(echo -n CitrusNetwork:oranges | base64)" -v http://127.0.0.1:8000/service/authors/
```