This API reference is organized by resource type. Each resource type has one or more data representations and one or more methods.

All MCRE API access is over HTTPS, and accessed via the https://api.panton.com/mcre. The relative path prefix /1/ indicates that we are currently using version 1 of the API.


# Resource types
## Files

For Files Resource details, see the resource representation page.

| URL | HTTP Verb | Functionality 
| --- | --- | --- 
| `/files/:fileId/copy` | POST | [Creates a copy of file]()
| `/files/:fileId` | GET | [Get file's metadata]() [Get file's content]()

## Users

Users related API goes under here

| URL | HTTP Verb | Functionality
| --- | --- | ---
| `/users` | POST | [User Sign Up](https://github.com/go-panton/mcre/wiki/API-Reference#user-sign-up)
| `/login` | GET | [Logging in]()
| `/logout` | POST | [Logging out]()
| `/users/:userId` | GET | [Retrieving User]()
| `/users/:userId` | PUT | [Update User]()
| `/users/:userId` | DELETE | [Delete User]()

---

## User Sign Up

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
```json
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