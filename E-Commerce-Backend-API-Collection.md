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

`
Sample Request: 
GET {{environment}}/api/categories
`

This GET route is used to retrieve a list of all the categories that are stored in our database.

##### Fetch Category By ID

`Sample Request:
GET {{environment}}/api/categories/:id
`

This GET route allows you to retrieve a give category record by its given ID.

##### Create New Category

`
Sample Request: 
POST {{environment}}/api/categories
`
<br>
`
Body:
{
"category_name": "Sample Category"
}
`

This POST route, allows a user to generate a new category entry in the database by supplying a "category_name".

##### Update Existing Category

`
Sample Request:
PUT {{environment}}/api/categories/:id
`
<br>
`
Body:
{
"category_name": "Sample Category2"
}
`

This PUT route allows a user to update an existing category entry by retrieving the given category by its ID and then updating that category with the new category name passed as part of the request body.

##### Remove Existing Category

`
Sample Request: 
DELETE {{environment}}/api/categories/:id
`

This DELETE route allows a user to remove an existing category by its ID. 

***

### Tags

#### Routes

##### Fetch All Tags

`
Sample Request:
GET {{environment}}/api/tags
`

This GET route allows a user to retrieve all the tags that are currently stored in the database.

##### Fetch Tag By ID

`
Sample Request:
GET {{environment}}/api/tags/:id
`

This GET route allows a user to retrieve a given tag by its ID.

##### Create New Tag

`
Sample Request:
POST {{environment}}/api/tags`
<br>

`
Body:
{
    "tag_name": "Retro"
}
`

This post route allows a user to create a new tag entry by passing a "tag_name" value as part of the request body.

##### Update Existing Tag

`
Sample Request:
PUT {{environment}}/api/tags/:id
`
<br>
`
Body:
{
    "tag_name": "Retro Music"
}
`

This PUT route allows a user to update an existing tag by identifying the given record with its ID and then updating said record with the "tag_name" supplied as part of the request body.

##### Remove Existing Tag

`
Sample Request:
DELETE {{environment}}/api/tags/:id
`

This DELETE route allows a user to delete a given tag by its given ID.


***