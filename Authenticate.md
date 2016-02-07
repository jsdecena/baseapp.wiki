To retrieve your token, create a post call (use [postman](https://www.getpostman.com/)) on the `api/v1/authenticate` with the `email` and `password` of the user as your post data. 

This will be used in retrieving data from your website which is protected by the JWT. For our example, your user information is very crucial and you do not want anyone in public to just access it so we protected it with a JWT or json web token. 

To do that, do a post in postman app:

![jwt](http://i.imgur.com/yIyQAkQ.png) 

Or in PHP

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => "http://example.com/api/v1/authenticate",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_POSTFIELDS => http_build_query(['email' => 'admin@admin.com, 'password' => 'Testing123']),
  CURLOPT_HTTPHEADER => array(
    "cache-control: no-cache",
    "content-type: application/x-www-form-urlencoded"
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
```