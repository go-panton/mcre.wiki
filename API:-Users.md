# Sign Up

Called when a user is signing up. As of current the only required fields are username and password, might include e-mail address to send verification email to user.

### HTTP Request
`POST https://api.panton.com/mcre/v1/users`

#### Parameters
None as of current

#### Body
| Property Name | Value | Description
| --- | --- | ---
| Username | string | Username set by User
| Password | string | Password set by User  

### HTTP Response

#### Header
```http
Status Code: 201 if created successfully, while Status Code 500 if there was server error  
Location: https://api.panton.com/mcre/v1/users/:userid
```
#### Body

The response body is encoded and pass back in json format.

```json
{
    "createdat": "2016-03-25T15:56:16.9270343+09:00"  
    "userid": "1"  
    "sessiontoken": "dsf2FDFW2ws"  
}
```

| Property Name | Value | Description
| --- | --- | ---
| createdat | time.Time | The time when the user is created
| userid | int | The user id of user
| sessiontoken | string | The session token that get assigned to user

# Login
Called when a user is trying to login. 

