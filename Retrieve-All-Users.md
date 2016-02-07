To retrieve all the users, make a `get` call in postman app with the endpoint `api/v1/user` but this time, you have to supply the token we generated from the authentication. 

Under the headers tab, your key should be `Authorization` and the value should be `Bearer {the generated token}`

![create user](http://i.imgur.com/FaH68Cb.png)

The response will be a paginated results of your users:

```
json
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
      "name": "John Doe",
      "email": "admin@admin.com",
      "created_at": "2016-02-06 17:05:37",
      "updated_at": "2016-02-07 00:28:56"
    },
    {
      "id": 2,
      "name": "Jake Doe",
      "email": "employee@employee.com",
      "created_at": "2016-02-06 17:05:37",
      "updated_at": "2016-02-07 00:29:08"
    }
  ]
}
```