To retrieve your token, create a post call (use [postman](https://www.getpostman.com/)) on the **`api/v1/authenticate`** with the **`email`** and **`password`** of the user as your post data. 

This will be used in retrieving data from your website which is protected by the JWT. For our example, your user information is very crucial and you do not want anyone in public to just access it so we protected it with a JWT or json web token. 

#### Request ####

```curl
curl -X POST 
-H "Cache-Control: no-cache"
-H "Content-Type: multipart/form-data"
-F "email=admin@admin.com"
-F "password=Testing123"
"http://localhost:8002/api/v1/authenticate"
```

#### Response ####

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImlzcyI6Imh0dHA6XC9cL2xvY2FsaG9zdDo4MDAyXC9hcGlcL3YxXC9hdXRoZW50aWNhdGUiLCJpYXQiOjE0NTUxNjYwNDcsImV4cCI6MTQ1NTE2OTY0NywibmJmIjoxNDU1MTY2MDQ3LCJqdGkiOiJlOTJmMzQ5YWY5MmFmNzA2ZDdkZTg2ZjQwNGFkMWFiZCJ9.h7iL9UT3DgUNq33ubHBs3uFiGSAjDeV9puVD6p84DRo"
}
```