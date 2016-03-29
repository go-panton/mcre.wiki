# 1. Downloading Files
## 1.1 Full Download
### Request

To download files, you make an authorised HTTP GET request to the file's resource URL and include the query parameter `alt=media`. 

```http
GET /files/${fileId}?alt=media HTTP/1.1
Host: api.panton.com
```

### Response

When the file upload is successful, the HTTP response is a 201 Created and the Location header which contains the URL for the file.

```http
Status: 201 Created
Location: http://files.parsetfss.com/bc9f32df-2957-4bb1-93c9-ec47d9870a05/tfss-db295fb2-8a8b-49f3-aad3-dd911142f64f-hello.txt
```

The response body is a JSON object containing the name of the file, which is the original file name prefixed with a unique identifier in order to prevent name collisions. This means you can save files with the same name, and the files will not overwrite one another.



```http
{
  "url": "http://files.parsetfss.com/bc9f32df-2957-4bb1-93c9-ec47d9870a05/tfss-db295fb2-8a8b-49f3-aad3-dd911142f64f-hello.txt",
  "name": "db295fb2-8a8b-49f3-aad3-dd911142f64f-hello.txt"
}
```

**Error**

|abc|dec|
|---|---|
|as|ss|

## 1.2 Partial Download
### Request

Partial download involves downloading only a specified portion of a file. You can specify the portion of the file you want to download by using a [byte range](https://www.w3.org/Protocols/rfc2616/rfc2616-sec14.html#sec14.35) with the Range header. For example:

```http
GET /files/${fileId}?alt=media HTTP/1.1
Host: api.panton.com
Range: bytes=500-999

```

### Response

When the file upload is successful, the HTTP response is a 201 Created and the Location header which contains the URL for the file.

```http
Status: 201 Created
Location: http://files.parsetfss.com/bc9f32df-2957-4bb1-93c9-ec47d9870a05/tfss-db295fb2-8a8b-49f3-aad3-dd911142f64f-hello.txt
```

The response body is a JSON object containing the name of the file, which is the original file name prefixed with a unique identifier in order to prevent name collisions. This means you can save files with the same name, and the files will not overwrite one another.



```http
{
  "url": "http://files.parsetfss.com/bc9f32df-2957-4bb1-93c9-ec47d9870a05/tfss-db295fb2-8a8b-49f3-aad3-dd911142f64f-hello.txt",
  "name": "db295fb2-8a8b-49f3-aad3-dd911142f64f-hello.txt"
}
```