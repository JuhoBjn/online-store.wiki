These might not be up-to-date so see the [REST Client file](https://github.com/JuhoBjn/online-store/blob/main/localhost.rest?plain=1) for the more up to date version of the routes.

## Check that backend is running

```
GET http://localhost:5000/healthz
```

## Signup

```
POST http://localhost:5000/api/users/signup
Content-Type: application/json
Accept: application/json
{
  "email": "timothy@tester.com",
  "password": "Timothy@tester12345"
}
```

## Login

```
POST http://localhost:5000/api/users/login
Content-Type: application/json
Accept: application/json
{
  "email": "timothy@tester.com",
  "password": "Timothy@tester12345"
}
```

## Send password reset link

```
POST http://localhost:5000/api/password-reset/send-reset-email
Content-Type: application/json
{
  "email": "timothy@tester.com"
}
```

## Reset password

```
POST http://localhost:5000/api/password-reset/set-new-password
Content-Type: application/json
{
  "token": "{{token}}",
  "password": "newPassword1"
}
```

## Update user information

Example for name. You can update many values just one call by changing the key:value pairs.
`first_name`, `last_name`, `email`, `postal_code`, `city`, `country`, `phone`

```
POST http://localhost:5000/api/users/updateUser
Content-Type: application/json
{
  "token": "{{token}}",
  "first_name": "Jorma",
  "last_name": "Korhonen",
}
```

## Find user by id

```
GET http://localhost:5000/api/users/{{user_id}}
Content-Type: application/json
Authorization: BEARER {{token}}
```

## Find all users

```
GET http://localhost:5000/api/users/
Content-Type: application/json
Authorization: BEARER {{token}}
```

## Delete user

```
DELETE http://localhost:5000/api/users/{{user_id}}
Content-Type: application/json
Authorization: BEARER {{token}}
```

## Send friend request

```
POST http://localhost:5000/api/users/{{user_id}}/friend-requests/{{receiver_user_id}}
Accept: application/json
Authorization: Bearer {{token}}
```

## Get list of sent friend requests

```
GET http://localhost:5000/api/users/{{user_id}}/friend-requests/sent
Accept: application/json
Authorization: Bearer {{token}}
```

## Get list of received friend requests

```
GET http://localhost:5000/api/users/{{user_id}}/friend-requests/received
Accept: application/json
Authorization: Bearer {{token}}
```

## Deny friend request

```
PUT http://localhost:5000/api/users/{{user_id}}/friend-requests/{{friend_request_id}}
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "status": "denied"
}
```

## Accept friend request

```
PUT http://localhost:5000/api/users/{{user_id}}/friend-requests/{{friend_request_id}}
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "status": "accepted"
}
```

## Get list of friends

```
GET http://localhost:5000/api/users/{{user_id}}/friends
Accept: application/json
Authorization: Bearer {{token}}
```

## Unfriend a user

```
DELETE http://localhost:5000/api/users/{{user_id}}/friends/{{friends_user_id}}
Accept: application/json
Authorization: Bearer {{token}}
```
