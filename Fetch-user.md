Almost the same with fetching all users, make a `get` request in this endpoint `/api/v1/user/1` to retrieve the specific user info. [Remember] Append the {user_id} in the end of the url and add the `Authorization Bearer {token}` in the header.

![get specific user](http://i.imgur.com/DyHyO58.png)

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => "http://example.com/api/v1/user/1",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "GET",
  CURLOPT_HTTPHEADER => array(
    "authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImlzcyI6Imh0dHA6XC9cL2xvY2FsaG9zdDo4MDAwXC9hcGlcL3YxXC9hdXRoZW50aWNhdGUiLCJpYXQiOjE0NTQ4MTQ5MDUsImV4cCI6MTQ1NDgxODUwNSwibmJmIjoxNDU0ODE0OTA1LCJqdGkiOiIyY2QxNDJiYzQ3YWNhMTA2ZjkxNzExY2JlNDViOGEwMSJ9.WrondixdPRu_bME01EjXwBeTf1ADXhKFf0D2ZM4qNmg",
    "cache-control: no-cache",
  ),
));

$response = curl_exec($curl);
$err = curl_error($curl);

curl_close($curl);

if ($err) {
  echo "cURL Error #:" . $err;
} else {
  echo $response;
}