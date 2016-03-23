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

| URL | HTTP Verb | Functionality
| --- | --- | ---
| `/1/login` | GET | [Logging in]()
| `/1/logout` | POST | [Logging out]() 


