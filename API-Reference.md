This API reference is organized by resource type. Each resource type has one or more data representations and one or more methods.

All API access is over HTTPS, and accessed via the https://api.panton.com domain. The relative path prefix /1/ indicates that we are currently using version 1 of the API.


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
| `/users` | POST | [User Sign Up]()
| `/login` | GET | [Logging in]()
| `/logout` | POST | [Logging out]()
| `/users/:userID` | GET | [Retrieving User]()
| `/users/:userID` | PUT | [Update User]()
| `/users/:userID` | DELETE | [Delete User]()

### User Sign Up

Called when a user is signing up. As of current the only required fields are username and password, might include e-mail address to send verification email to user.

#### HTTP Request
`POST https://localhost:8282/users/v1`

#### Parameters
None as of current

#### Request Body
| Property Name | Value | Description
| --- | --- | ---
| Username | string | Username set by User
| Password | string | Password set by User  
