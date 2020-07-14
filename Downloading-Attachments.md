To download attached files, you first need to obtain the Download URI for the Attachment. This can be obtained by making a `GET` request to either the `Attachment` resource directly, or the `/Attachment` resource on the linked resource, for example:

```
GET https://my-instance.gotechnology.online/api/Attachment/63432d55-d541-4879-b4cc-9a6b4bb800a8
```
or
```
GET https://my-instance.gotechnology.online/api/SubSystem/MySS-001/Attachment
```

This will return either a single Attachment, or an array of Attachments (in the second example) which contain URIs for Download. Note that the URIs may expire after a certain length of time, so should be used immediately.

```
{   
  "FileName": "My Attachment",
  ...
  "DownloadUri": "https://my-instance.gotechnology.online/api/Attachment/63432d55-d541-4879-b4cc-9a6b4bb800a8/File",
  "UploadUri": "https://my-instance.gotechnology.online/api/Attachment/63432d55-d541-4879-b4cc-9a6b4bb800a8/File"
}
```
To download the file, make a GET request to the Download URI:

**Request**
```
GET https://my-instance.gotechnology.online/api/Attachment/63432d55-d541-4879-b4cc-9a6b4bb800a8/File
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Accept: application/json
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e
```
**Response**
```
200 OK
Content-Length: 33104
Content-Type:application/pdf
<Binary File contents>
```