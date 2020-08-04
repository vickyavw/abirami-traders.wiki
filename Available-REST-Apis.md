### Run
```bash
$ ./gradlew appRun
```

### APIs
* Get all items
    - Method: `GET`
    - URL: `localhost:8080/api/products`
    - Response body data type: JSON -List of Product objects
    - Success code: 200 Ok
* Add new item
    - Method: `POST`
    - URL: `localhost:8080/api/products`
    - Response body data type: JSON - Product object
    - Success code: 200 Created
* Get an item
    - Method: `GET`
    - URL: `localhost:8080/api/products/{productId}`
    - Response body data type: JSON - Product object
    - Success code: 200 Ok
* Update an item
    - Method: `PUT`
    - URL: `localhost:8080/api/products/{productId}`
    - Request body data type: JSON
    - Response body data type: JSON - Product object
    - Success code: 200 Ok
* Delete an item
    - Method: `DELETE`
    - URL: `localhost:8080/api/products/{productId}`
    - Success code: 204 No Content