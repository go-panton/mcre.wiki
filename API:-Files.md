# Downloading Files

To download files, you make an authorised HTTP GET request to the file's resource URL and include the query parameter `alt=media`. 


## Request

### HTTP Request
```http
GET /files/${fileId}?alt=media HTTP/1.1
Host: api.panton.com
```
### Parameters

|Path Param | Value | Description
| --- | --- | ---
| fileId | string | File's id

|Query Param | Value | Description
| --- | --- | ---
| alt | string | "media"

### Body

Do not supply a request body with this method.


## Response

### HTTP Response
```http
GET /files/${fileId}?alt=media HTTP/1.1
Host: api.panton.com
```

