### Run
```bash
$ ./gradlew appRun
```

### APIs
* Get all items
    - Method: `GET`
    - URL: `localhost:8080/api/items`
    - Response body data type: JSON
    - Success code: 200 Ok
* Add new item
    - Method: `POST`
    - URL: `localhost:8080/api/items`
    - Success code: 201 Created
* Get an item
    - Method: `GET`
    - URL: `localhost:8080/api/items/{itemId}`
    - Response body data type: JSON
    - Success code: 200 Ok
* Update an item
    - Method: `PUT`
    - URL: `localhost:8080/api/items/{itemId}`
    - Request body data type: JSON
    - Response body data type: JSON
    - Success code: 200 Ok
* Delete an item
    - Method: `DELETE`
    - URL: `localhost:8080/api/items/{itemId}`
    - Success code: 204 No Content