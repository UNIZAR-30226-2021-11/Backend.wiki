# Create a new user
* URL: `{{HOST}}/api/v1/users/`
* Method: `POST`
* JSON Body: 
```
{
    "username": "javierherrer", 
    "email": "776609@unizar.es", 
    "location": "Terrer", 
    "password": "123456"
}
```
* Success Response: 

```
{
    "user": {
        "id": 1,
        "username": "javierherrer",
        "email": "776609@unizar.es",
        "location": "Terrer",
        "created_at": "0001-01-01T00:00:00Z",
        "updated_at": "0001-01-01T00:00:00Z"
    }
}
```
# Login
* URL: `{{HOST}}/api/v1/users/login/`
* Method: `POST`
* JSON Body: 
```
{
    "username": "javierherrer", 
    "password": "123456"
}
```
* Success Response: 

```
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6OX0.wXdXMGVPP4Dg0WPr-cC--drRXpJxFpeVmvaw1DpEaUA",
    "user": {
        "id": 9,
        "username": "javierherrer",
        "email": "javier@unizar.es",
        "location": "Terrer",
        "created_at": "2021-03-25T12:40:25.942235Z",
        "updated_at": "2021-03-25T12:40:25.942235Z"
    }
}
```
# 🔒 Response one user by username
* URL: `{{HOST}}/api/v1/users/{username}`
* Method: `GET`
* URL Params Required: `username=[string]`
* Success Response: 
```
{
    "user": {
        "id": 9,
        "username": "javierherrer",
        "email": "javier@unizar.es",
        "location": "Terrer",
        "games_won": 10,
        "games_lost": 9,
        "created_at": "2021-03-25T12:40:25.942235Z",
        "updated_at": "2021-03-25T12:40:25.942235Z"
    }
}
```
# 🔒 Update a stored user by id
* URL: `{{HOST}}/api/v1/users/{id}`
* Method: `PUT`
* URL Params Required: `id=[integer]`
* JSON Body:
```
{
    "email": "javier@unizar.es",
    "location": "Calatayud"
}
```
# 🔒 Remove a stored user by id
* URL: `{{HOST}}/api/v1/users/{id}`
* Method: `DELETE`
* URL Params Required: `id=[integer]`