### Run
```bash
$ ./gradlew appRun
```

### APIs
* Get all items
    - Method: `GET`
    - URL: `localhost:9000/api/item`
    - Response body data type: JSON
    - Success code: 200 Ok
* Add new item
    - Method: `POST`
    - URL: `localhost:9000/api/item`
    - Success code: 201 Created
* Get an item
    - Method: `GET`
    - URL: `localhost:9000/api/item/{itemId}`
    - Response body data type: JSON
    - Success code: 200 Ok
* Update an item
    - Method: `PUT`
    - URL: `localhost:9000/api/item/{itemId}`
    - Request body data type: JSON
    - Response body data type: JSON
    - Success code: 200 Ok
* Delete an item
    - Method: `DELETE`
    - URL: `localhost:9000/api/item/{itemId}`
    - Success code: 204 No Content