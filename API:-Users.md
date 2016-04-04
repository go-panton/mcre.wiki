# 1.1 Sign Up

Called when a user is signing up. As of current the only required fields are username and password, might include e-mail address to send verification email to user.

### 1.1.1 HTTP Request
`POST https://api.panton.com/mcre/v1/users`

#### Parameters
None as of current

#### Body
| Property Name | Value | Description
| --- | --- | ---
| Username | string | Username set by User
| Password | string | Password set by User  

### 1.1.2 HTTP Response

#### Header
```http
Status Code: 201 if created successfully, while Status Code 500 if there was server error  
Location: https://api.panton.com/mcre/v1/users/:userid
```
#### Body

The response body is encoded and pass back in json format.

```json
{
    "createdAt": "2016-03-25T15:56:16.9270343+09:00", 
    "userid": "1", 
    "sessiontoken": "dsf2FDFW2ws"  
}
```

| Property Name | Value | Description
| --- | --- | ---
| createdAt | time.Time | The time when the user is created
| userid | int | The user id of user
| sessiontoken | string | The session token that get assigned to user

### 1.1.3 Error Code
| Name | Code | Description
| --- | --- | ---
| Username Missing | 400 | The username is missing or empty.
| Password Missing | 400 | The password is missing or empty.
| Username Taken | 400 | The username has already been taken.

# 1.2 Login
Called when a user is trying to login. 

### 1.2.1 HTTP Request
```HTTP
GET /users/v1/login/{$username}&{$password}
```
Note: $username & $password are both url-encoded before passing

### 1.2.2 HTTP Response
Status Code 200 if login is success, 400 on invalid operation (such as missing username or password) and 403 if login has failed. 

#### Response Body
```json
{
  "url": "https://api.panton.com/mcre/v1/users/:userid",
  "tokenString": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ"
}
```
Note: Should the token string get passed back in the body? might require more thinking...(Due to security concern it's best user doesn't get the token string as of current development stage I am including it for testing purpose)

| Property Name | Value | Description
| --- | --- | ---
| url | string | The url that the user will be redirected to.
| tokenString | string | The token that will be generated to user for the operation after login. 

#### 1.2.3 Error Code
| Name | Code | Description
| --- | --- | ---
| Username missing | 400 | The username is missing or empty.
| Password missing | 400 | The password is missing or empty.
| User not found | 400 | No such user in database.
| Wrong password | 403 | The password user provide is incorrect.
 