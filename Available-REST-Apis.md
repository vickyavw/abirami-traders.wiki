### Run
```bash
$ ./gradlew appRun
```

### APIs
## Get all items
    - Method: `GET`
    - URL: `localhost:8080/api/products`
    - Query Params (optional) :
      * `productType` - Type of product - Allowed values - 'CALENDAR','DIARY','BOX','LABEL'
      * `queryParams` - String which is exactly similar like request query params. Eg. productName=dummy&priceMin=1&priceMax=100
      * `sortBy` - Default is productName - Param on which to sort. Eg. productId or productName etc. Only single value allowed
      * `sortDirection` - Default is asc - Direction to sort. Eg. asc or desc only. 
      * `pageSize` - Default is 50 - Number of records to return.
      * `pageNumber` - Default is 1 - Used for pagination along with pageSize to read page wise. 
    - Response body data type: JSON -List of Product objects
    - Success code: 200 Ok
## Add new item
    - Method: `POST`
    - URL: `localhost:8080/api/products`
    - Response body data type: JSON - Product object
    - Success code: 200 Created
## Get an item
    - Method: `GET`
    - URL: `localhost:8080/api/products/{productId}`
    - Response body data type: JSON - Product object
    - Success code: 200 Ok
## Update an item `<yet to be implemented>`
    - Method: `PUT`
    - URL: `localhost:8080/api/products/{productId}`
    - Request body data type: JSON
    - Response body data type: JSON - Product object
    - Success code: 200 Ok
## Delete an item `<yet to be implemented>`
    - Method: `DELETE`
    - URL: `localhost:8080/api/products/{productId}`
    - Success code: 204 No Content
## Get items based on conditions
    - Method: `GET`
    - URL: `localhost:8080/api/products/query`
    - Query Params (optional) :
      * `productType` - Type of product - Allowed values - 'CALENDAR','DIARY','BOX','LABEL'
      * `queryParams` - String which is exactly similar like request query params. Eg. productName=dummy&priceMin=1&priceMax=100
      * `sortBy` - Default is productName - Param on which to sort. Eg. productId or productName etc. Only single value allowed
      * `sortDirection` - Default is asc - Direction to sort. Eg. asc or desc only. 
      * `pageSize` - Default is 50 - Number of records to return.
      * `pageNumber` - Default is 1 - Used for pagination along with pageSize to read page wise. 
    - Response body data type: JSON - List of Products.
    - Success code: 200 Ok
## Get related products - Relation is based on same category and same format of the product that is sent
    - Method: `GET`
    - URL: `localhost:8080/api/products/related/{productId}`
    - Query Params (optional) :
      * `expectedCount` - Default is 4 - Number of products to fetch which are related to product sent. 
    - Response body data type: JSON - List of Products.
    - Success code: 200 Ok