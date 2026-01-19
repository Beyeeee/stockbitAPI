1. TC-API-001

Scenario
Get users by valid quantity

Request
GET /users?_quantity=5

Expected result
Get 5 users with status 200

2. TC-API-002

Scenario
Get products by valid quantity

Request
Get /products?_quantity=3

Expected result
Get 3 products with status 200

3. TC-API-003

Scenario
Get books by valid Locale

Request
Get /books?_locale=q

Expected Result
API should return an error.



