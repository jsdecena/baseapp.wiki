To delete a user, make **DELETE** request to this endpoint `/api/v1/user/:id`

#### Request ####

```curl
curl -X DELETE 
-H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImlzcyI6Imh0dHA6XC9cL2xvY2FsaG9zdDo4MDAyXC9hcGlcL3YxXC9hdXRoZW50aWNhdGUiLCJpYXQiOjE0NTUxNjYwNDcsImV4cCI6MTQ1NTE2OTY0NywibmJmIjoxNDU1MTY2MDQ3LCJqdGkiOiJlOTJmMzQ5YWY5MmFmNzA2ZDdkZTg2ZjQwNGFkMWFiZCJ9.h7iL9UT3DgUNq33ubHBs3uFiGSAjDeV9puVD6p84DRo" 
-H "Cache-Control: no-cache" 
-H "Postman-Token: 8c5f8b86-cfce-21af-cc5d-ea71892bf2f9" 
-H "Content-Type: application/x-www-form-urlencoded" 
-d 'false' 
"http://localhost:8002/api/v1/user/2"

#### Response ####

```json
{
  "data": {
    "message": "User deleted successfully"
  }
}
```