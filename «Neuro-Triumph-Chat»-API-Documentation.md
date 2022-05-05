> Root: [http://188.187.188.37:8001/api/v1/](http://188.187.188.37:8001/api/v1/)

## 🟢 GET | Get user

`/user`
```
# Response
{
  "email": <string>
}
```

## 🟡 POST | Register

`/register`
```
# Request
{
  "email": <string>,
  "password": <string>
}
```

## 🔵 PUT | Confirmation events

`/user/confirm`  
`/user/delete/confirm`  
`/user/password_update/confirm`  
`/user/email_update/confirm`
```
# Request
{
  "token": <string>
}
```

## 🔴 DELETE | Delete account

`/user`
```
# Request
{
  "password": <string>
}
```