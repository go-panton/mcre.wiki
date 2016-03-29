# Downloading Files

To download files, you make an authorised HTTP GET request to the file's resource URL and include the query parameter `alt=media`. 


## Request

### HTTP Request
```http
GET /files/${fileId}?alt=media HTTP/1.1
Host: api.panton.com
Content-Type: application/json; charset=utf-8
Content-Length: 19

{"status": "ok", "extended": true}
```


### Parameters

