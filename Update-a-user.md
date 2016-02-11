To update a user, make **PUT** request to this endpoint `/api/v1/user/:id`

#### Request ####

```curl
curl -X PUT 
-H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImlzcyI6Imh0dHA6XC9cL2xvY2FsaG9zdDo4MDAyXC9hcGlcL3YxXC9hdXRoZW50aWNhdGUiLCJpYXQiOjE0NTUxNjYwNDcsImV4cCI6MTQ1NTE2OTY0NywibmJmIjoxNDU1MTY2MDQ3LCJqdGkiOiJlOTJmMzQ5YWY5MmFmNzA2ZDdkZTg2ZjQwNGFkMWFiZCJ9.h7iL9UT3DgUNq33ubHBs3uFiGSAjDeV9puVD6p84DRo" 
-H "Cache-Control: no-cache" 
-H "Content-Type: application/x-www-form-urlencoded" 
-d 'email=user%40user.com' 
"http://localhost:8002/api/v1/user/2"
```

#### Response ####

```json
{
  "data": {
    "id": 2,
    "name": "Jake Employee Doe",
    "email": "user@user.com",
    "created_at": "2016-02-06 17:05:37",
    "updated_at": "2016-02-11 05:05:17"
  }
}
```