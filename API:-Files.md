# Downloading Files
## Request
To download files, you make an authorised HTTP GET request to the file's resource URL and include the query parameter `alt=media`. 

```http
GET /files/${fileId}?alt=media HTTP/1.1
Host: api.panton.com
```

## Response

When the file upload is successful, the HTTP response is a 201 Created and the Location header which contains the URL for the file:

```http
Status: 201 Created
Location: http://files.parsetfss.com/bc9f32df-2957-4bb1-93c9-ec47d9870a05/tfss-db295fb2-8a8b-49f3-aad3-dd911142f64f-hello.txt

{
  "url": "http://files.parsetfss.com/bc9f32df-2957-4bb1-93c9-ec47d9870a05/tfss-db295fb2-8a8b-49f3-aad3-dd911142f64f-hello.txt",
  "name": "db295fb2-8a8b-49f3-aad3-dd911142f64f-hello.txt"
}
```
