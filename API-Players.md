# 🔒 Create a new player
* URL: `{{HOST}}/api/v1/players/`
* Method: `POST`
* JSON Body: 
```
{
    "user_id": 9,
    "pair_id": 13
}
```
* Success Response: 

```
{
    "player": {
        "id": 18,
        "user_id": 9,
        "pair_id": 13
    }
}
```