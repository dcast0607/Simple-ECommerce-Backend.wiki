Welcome to the Simple-ECommerce-Backend API Documentation!

If you'd like to make life easier for yourself, I would recommend that you utilize the Postman collection that we've already created. Please use the button below if you'd like to use that. 

[![Run in Postman](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/7aeca72e5a83b23f88ce?action=collection%2Fimport)

## Methods

`WHERE {{environment}} is the base URL of the environment in which you are working.`

`WHERE :id is the ID of an entity.`

***

### Products

#### Routes

##### Fetch All Products

`
Sample Request: 
GET {{environment}}/api/products
`

This GET request will fetch all of the products that exist in our database, we should also return some information about the category and tags associated to the product. 

##### Fetch Product By ID

`
Sample Request: 
GET {{environment}}/api/products/:id
`

This GET request will fetch a single product from the database by its given ID. 

##### Create New Product

`
Sample Request:
POST {{environment}}/api/products
`
<br>
`
Body:
{
    "product_name": "Softball",
    "price": 200.00,
    "stock": 10,
    "tagIds": [1, 2, 3, 4]
}
`

This POST request creates a new entry in the database for a product.

##### Update Existing Product

`
Sample Request:
PUT {{environment}}/api/products/:id
`
<br>
`
{
    "product_name": "Basketball",
    "price": 150.00,
    "stock": 4,
    "tagIds": [1, 2, 3]
}
`

This PUT route allows you to update an existing product entry on the database. We use the ID that is passed as part of the request to identify the database entry and then update that entry with the data passed as part of the request body.

##### Delete Existing Product
`
Sample Request:
DELETE {{environment}}/api/products/:id
`

This DELETE route allows you to remove an existing record from the database, we use the ID that you pass as part of the request parameters to identify the record that needs to be deleted. 

***

### Categories

#### Routes

##### Fetch All Categories

##### Fetch Category By ID

##### Create New Category

##### Update Existing Category

##### Remove Existing Category

***

### Tags

#### Routes

##### Fetch All Tags

##### Fetch Tag By ID

##### Create New Tag

##### Update Existing Tag

##### Remove Existing Tag

***