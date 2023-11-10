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
# **Send password reset link - success<br>**

POST http://localhost:5000/api/password-reset/send-reset-email<br>
Content-Type: application/json<br>
{<br>
    "email": "timothy@tester.com"<br>
}<br>
***
# **Send password reset link - email not found<br>**

POST http://localhost:5000/api/password-reset/send-reset-email<br>
Content-Type: application/json<br>
{<br>
    "email": "does.not.exist@test.example.com"<br>
}<br>
***
# **Reset password - invalid token<br>**

POST http://localhost:5000/api/password-reset/set-new-password<br>
Content-Type: application/json<br>
{<br>
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImFhYWFhYWFhLTA2MTUtNGQwNC1hNzk1LTljNTc1NmVmNWY0YyIsImlhdCI6MTY4MTI0NTEyMywiZXhwIjoxNjgxMjQ2MjIzfQ.oh9fSC9MHyk5iX3ZuFoPsd6WXGF5laNg_ysyAULZ1ws",<br> 
    "password": "newPassword1"<br>
}<br>
***
# **Reset password - expired<br>**

POST http://localhost:5000/api/password-reset/set-new-password<br>
Content-Type: application/json<br>
{<br>
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImFhYWFhYWFhLTA2MTUtNGQwNC1hNzk1LTljNTc1NmVmNWY0YyIsImlhdCI6MTY4MTI0NTEyMywiZXhwIjoxNjgxMjQ2MzIzfQ.7O80aKMcONZ7ulFZgfd4tBOB3md4vDg0zG-7A8zTa-U", <br>
    "password": "newPassword1"<br>
}<br>
***
# **Reset password - success<br>**

POST http://localhost:5000/api/password-reset/set-new-password<br>
Content-Type: application/json<br>
{<br>
    "token": "{{token}}",<br> 
    "password": "newPassword1"<br>
}<br>
***
# **Reset password - fail password checks<br>**

POST http://localhost:5000/api/password-reset/set-new-password<br>
Content-Type: application/json<br>
{<br>
    "token": "{{token}}", <br>
    "password": "newpassword"<br>
}<br>
***
# **Update user example for name.<br>** 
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
{<br>
    "token": "{{token}}"<br>
}<br>
***
# **Find all users<br>**

GET http://localhost:5000/api/users/<br>
Content-Type: application/json<br>
{<br>
   "token": "{{token}}"<br>
}<br>
***
# **Delete user<br>**

DELETE http://localhost:5000/api/users/{{user_id}}<br>
Content-Type: application/json<br>
{<br>
    "token": "{{token}}"<br>
}<br>