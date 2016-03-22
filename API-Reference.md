This API reference is organized by resource type. Each resource type has one or more data representations and one or more methods.

All API access is over HTTPS, and accessed via the https://api.panton.com domain. The relative path prefix /1/ indicates that we are currently using version 1 of the API.


# Resource types
## Files

For Files Resource details, see the resource representation page.

Method | URL | HTTP Verb | Description 
--- | --- | --- | --- 
[copy]() | `/files/:fileId/copy` | POST | Creates a copy of a file and applies any requested updates with patch semantics.
[get]()  | `/files/:fileId` | GET | Gets a file's metadata or content by ID.