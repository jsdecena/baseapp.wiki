To create a user, make **POST** request to this endpoint `/api/v1/user`

#### Request ####

```curl
curl -X POST 
-H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImlzcyI6Imh0dHA6XC9cL2xvY2FsaG9zdDo4MDAyXC9hcGlcL3YxXC9hdXRoZW50aWNhdGUiLCJpYXQiOjE0NTUxNjYwNDcsImV4cCI6MTQ1NTE2OTY0NywibmJmIjoxNDU1MTY2MDQ3LCJqdGkiOiJlOTJmMzQ5YWY5MmFmNzA2ZDdkZTg2ZjQwNGFkMWFiZCJ9.h7iL9UT3DgUNq33ubHBs3uFiGSAjDeV9puVD6p84DRo" 
-H "Cache-Control: no-cache" 
-H "Content-Type: application/x-www-form-urlencoded" 
-d 'email=jane%40doe.com&password=Testing123' 
"http://localhost:8002/api/v1/user/"
```

#### Response ####

```json
{
  "email": "jane@doe.com",
  "updated_at": "2016-02-11 05:00:18",
  "created_at": "2016-02-11 05:00:18",
  "id": 3
}
```