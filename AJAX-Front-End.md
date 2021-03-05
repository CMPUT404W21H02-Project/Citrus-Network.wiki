## **Getting Non-Followers**
#### ``/service/author/{AUTHOR_ID}/nonfollowers/``  to retrieve a list of users the logged in author may follow (requires authorization)
- Request method: GET

```

function fetchJSON(url) {

            var request = new Request(url);

            return fetch(request).then((response) => {

                if (response.status === 200 || response.status == 404) { 

                    return response.json(); // return a Promise

                } else {

                    alert("Something went wrong: " + response.status);

                }
            });
        }

```
