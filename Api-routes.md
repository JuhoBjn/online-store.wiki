**@token = {{login.response.body.token}}<br>**
**@user_id = {{login.response.body.id}}<br>**

**Check that backend is even running<br>**
http://localhost:5000/healthz<br>

***
# **Signup<br>**

POST http://localhost:5000/api/users/signup<br>
Content-Type: application/json<br>
Accept: application/json<br>
{<br>
  "email": "timothy@tester.com",<br>
  "password": "Timothy@tester12345"<br>
}<br>
***
# **Login<br>**

POST http://localhost:5000/api/users/login<br>
Content-Type: application/json<br>
Accept: application/json<br>
{<br>
  "email": "timothy@tester.com",<br>
  "password": "Timothy@tester12345"<br>
}<br>
***
# **Send password reset link <br>**

POST http://localhost:5000/api/password-reset/send-reset-email<br>
Content-Type: application/json<br>
{<br>
    "email": "timothy@tester.com"<br>
}<br>
***

# **Reset password <br>**

POST http://localhost:5000/api/password-reset/set-new-password<br>
Content-Type: application/json<br>
{<br>
    "token": "{{token}}",<br> 
    "password": "newPassword1"<br>
}<br>
***

# **Update user information<br>** 
**Example for name. You can update many values just one call by changing the key<br>**
first-name, last_name, email, postal_code, city, country, phone<br>> > 

POST http://localhost:5000/api/users/updateUser<br>
Content-Type: application/json<br>
{<br>
    "token": "{{token}}", <br>
    "first_name": "Jorma",<br>
    "last_name": "Korhonen",<br>
}<br>
***

# **Find user by id<br>**

GET http://localhost:5000/api/users/{{user_id}}<br>
Content-Type: application/json<br>
Authorization: BEARER {{token}}
***

# **Find all users<br>**

GET http://localhost:5000/api/users/<br>
Content-Type: application/json<br>
Authorization: BEARER {{token}}
***

# **Delete user<br>**

DELETE http://localhost:5000/api/users/{{user_id}}<br>
Content-Type: application/json<br>
Authorization: BEARER {{token}}
***

# **Send friend request<br>**

POST http://localhost:5000/api/users/{{user_id}}/friend-requests/{{receiver_user_id}}<br>
Accept: application/json<br>
Authorization: Bearer {{token}}
***

# **Get list of sent friend requests<br>**

GET http://localhost:5000/api/users/{{user_id}}/friend-requests/sent<br>
Accept: application/json<br>
Authorization: Bearer {{token}}
***

# **Get list of received friend requests<br>**

GET http://localhost:5000/api/users/{{user_id}}/friend-requests/received<br>
Accept: application/json<br>
Authorization: Bearer {{token}}
***

# **Deny friend request<br>**

PUT http://localhost:5000/api/users/{{user_id}}/friend-requests/{{friend_request_id}}<br>
Content-Type: application/json<br>
Authorization: Bearer {{token}}

{<br>
    "status": "denied"<br>
}<br>
***

# **Accept friend request<br>**

PUT http://localhost:5000/api/users/{{user_id}}/friend-requests/{{friend_request_id}}<br>
Content-Type: application/json<br>
Authorization: Bearer {{token}}

{<br>
    "status": "accepted"<br>
}<br>
***

# **Get list of friends<br>**

GET http://localhost:5000/api/users/{{user_id}}/friends<br>
Accept: application/json<br>
Authorization: Bearer {{token}}
***

# **Unfriend a user<br>**

DELETE http://localhost:5000/api/users/{{user_id}}/friends/{{friends_user_id}}<br>
Accept: application/json<br>
Authorization: Bearer {{token}}
***






