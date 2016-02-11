To retrieve all the users, make a `get` call in postman app with the endpoint `api/v1/user` but this time, you have to supply the token we generated from the authentication. 

Under the headers tab, your key should be `Authorization` and the value should be `Bearer {the generated token}`

#### Request ####

```curl
curl -X GET 
-H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImlzcyI6Imh0dHA6XC9cL2xvY2FsaG9zdDo4MDAyXC9hcGlcL3YxXC9hdXRoZW50aWNhdGUiLCJpYXQiOjE0NTUxNjYwNDcsImV4cCI6MTQ1NTE2OTY0NywibmJmIjoxNDU1MTY2MDQ3LCJqdGkiOiJlOTJmMzQ5YWY5MmFmNzA2ZDdkZTg2ZjQwNGFkMWFiZCJ9.h7iL9UT3DgUNq33ubHBs3uFiGSAjDeV9puVD6p84DRo" 
-H "Cache-Control: no-cache" 
"http://localhost:8002/api/v1/user"
```

#### Response ####

```json
{
  "total": 2,
  "per_page": 10,
  "current_page": 1,
  "last_page": 1,
  "next_page_url": null,
  "prev_page_url": null,
  "from": 1,
  "to": 2,
  "data": [
    {
      "id": 1,
      "name": "John Admin Doe",
      "email": "admin@admin.com",
      "created_at": "2016-02-06 17:05:37",
      "updated_at": "2016-02-07 00:28:56"
    },
    {
      "id": 2,
      "name": "Jake Employee Doe",
      "email": "employee@employee.com",
      "created_at": "2016-02-06 17:05:37",
      "updated_at": "2016-02-07 00:29:08"
    }
  ]
}
```