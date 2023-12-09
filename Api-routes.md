These might not be completely up-to-date so see the [REST Client file](https://github.com/JuhoBjn/online-store/blob/main/localhost.rest?plain=1) for the more up to date version of the routes.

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

### Create event - with image

```
POST http://localhost:5000/api/events
Content-Type: multipart/form-data; boundary=--contentboundary
Authorization: Bearer {{token}}

----contentboundary
Content-Disposition: form-data; name="json"
Content-Type: application/json

{
  "name": "Test Event",
  "description": "This is a test event",
  "starts_at": "2021-02-01T00:00:00.000Z",
  "ends_at": "2021-02-01T00:00:00.000Z"
}
----contentboundary
Content-Disposition: form-data; name="file"; filename="red.jpg"
Content-Type: image/jpeg

<file data here>

----contentboundary--
```

### Create event - no image

```
POST http://localhost:5000/api/events
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "name": "Test Event",
  "description": "This is a test event",
  "starts_at": "2021-02-01T00:00:00.000Z",
  "ends_at": "2021-02-01T12:00:00.000Z"
}
```

### Delete event

```
DELETE http://localhost:5000/api/events/{{event_id}}
Authorization: Bearer {{token}}
```

### Update event

```
PATCH http://localhost:5000/api/events/{{event_id}}
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "name": "Test Event Updated",
  "description": "This is a updated test event",
  "starts_at": "2021-02-01T06:00:00.000Z",
  "ends_at": "2021-02-01T18:00:00.000Z"
}
```

### Update event

```
PATCH http://localhost:5000/api/events/{{event_id}}
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "starts_at": "2021-02-04T06:00:00.000Z",
  "ends_at": "2021-02-05T18:00:00.000Z"
}
```

### Get event details

```
GET http://localhost:5000/api/events/{{event_id}}
Authorization: Bearer {{token}}
```

### Get list of events with pagination

```
GET http://localhost:5000/api/events?limit=10&page=1
Authorization: Bearer {{token}}
```

### Get list of events

```
GET http://localhost:5000/api/events
Authorization: Bearer {{token}}
```

### Signup as event attendee

```# @prompt event_id Enter event id
POST http://localhost:5000/api/events/{{event_id}}/attendees
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "user_id": "{{user_id}}"
}
```

### Get list of event attendees

```# @prompt event_id Enter event id
GET http://localhost:5000/api/events/{{event_id}}/attendees
Authorization: Bearer {{token}}
```

### Delete event attendee

```# @prompt event_id Enter event id
# @prompt user_id Enter user id
DELETE http://localhost:5000/api/events/{{event_id}}/attendees/{{user_id}}
Authorization: Bearer {{token}}
```

### Get list of events for a user

```
GET http://localhost:5000/api/users/{{user_id}}/events
Authorization: Bearer {{token}}
```

### Create news article - with image

```
POST http://localhost:5000/api/news
Content-Type: multipart/form-data; boundary=--contentboundary
Authorization: Bearer {{token}}

----contentboundary
Content-Disposition: form-data; name="json"
Content-Type: application/json

{
  "headline": "Test News",
  "body": "This is a test news article",
  "link": "https://example.com/test-news"
}
----contentboundary
Content-Disposition: form-data; name="file"; filename="red.jpg"
Content-Type: image/jpeg

<file data here>

----contentboundary--
```

### Create news article - no image

```
POST http://localhost:5000/api/news
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "headline": "Test News",
  "body": "This is a test news article",
  "link": "https://example.com/test-news"
}
```

### Delete news article

```
# @prompt news_id Enter news article id
DELETE http://localhost:5000/api/news/{{news_id}}
Authorization: Bearer {{token}}
```

### Update news article

```# @prompt news_id Enter news article id
PATCH http://localhost:5000/api/news/{{news_id}}
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "headline": "Updated Test News",
  "body": "This is an updated test news article",
  "link": "https://example.com/updated-test-news"
}
```

### Update news article (partial update)

```# @prompt news_id Enter news article id
PATCH http://localhost:5000/api/news/{{news_id}}
Content-Type: application/json
Authorization: Bearer {{token}}

{
  "body": "This is some updated test news article body"
}
```

### Get news article details

```# @prompt news_id Enter news article id
GET http://localhost:5000/api/news/{{news_id}}
Authorization: Bearer {{token}}
```

### Get list of news articles with pagination

```
GET http://localhost:5000/api/news?limit=10&page=1
Authorization: Bearer {{token}}
```

### Get list of news articles

```
GET http://localhost:5000/api/news
Authorization: Bearer {{token}}
```
