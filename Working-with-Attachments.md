Many of the endpoints within the API allow files to be included as attachments to records. For example you may wish to store a PDF diagram which provides guidance on the work to be carried out for a Tag ITR, or attach photos which show successful completion of Preservation activity.

The Swagger documentation provides a complete list of resources which support Attachments, and also specifies the types of content which can be uploaded. 

## Uploading Files

There are two steps to creating a new Attachment: `POST` a new `Attachment` resource, then `PUT` the file contents.

### Step 1: Create an Attachment
First send the details of the Attachment which creates the record and marks it with a File Status of 'Pending'. If successful, the API will respond with `201 - Created` status and return a `Location` header which tells you where to upload the file. In this example, we create a new Attachment on Drawing 'DRG001':

**Request**
```
POST https://my-instance.gotechnology.online/api/Drawing/DRG001/Attachment
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Content-Type: application/json
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e

{
  "FileName": "My new Attachment",
  "Description": "Description of my Attachment"
}
```
**Response**
```
201 Created
Location: https://my-instance.gotechnology.online/api/Attachment/63432d55-d541-4879-b4cc-9a6b4bb800a8/File

{
  "ID": "63432d55-d541-4879-b4cc-9a6b4bb800a8",  
  "FileName": "My new Attachment",
  "Description": "Description of my Attachment",
  "FileLength": 0,
  "FileExtension": null,
  "FileStatus": "Pending",
  "DownloadUri": null,
  "UploadUri": "https://my-instance.gotechnology.online/api/Attachment/63432d55-d541-4879-b4cc-9a6b4bb800a8/File"
}
```

### Step 2: Upload the file
After creating the Attachment record in the previous step, the file contents should be uploaded to the URI received in the `Location` response header. Note that this URI may expire after a certain length of time, so it should be used immediately.

The following request headers are especially important when uploading files:

* **Content-Type:** Should specify the Media Type of the file contents, for example `application/pdf`, `image/png` etc. The Swagger documentation for the `Attachment` endpoint contains a list of file types supported for Attachments.
* **Content-Length:** Should specify the file size in bytes (many API clients will set this automatically)

**Request**
```
PUT https://my-instance.gotechnology.online/api/Attachment/63432d55-d541-4879-b4cc-9a6b4bb800a8/File
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Content-Type: application/pdf
Content-Length: 33104
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e
<Binary File contents>
```

**Response**
```
204 No Content
```

## Replacing Files
To replace the file content of an Attachment, simply make another `PUT` request to the Upload URI for the attachment. To discover the current upload URI, `GET` the Attachment via the API which will return both the Upload and Download URIs in the response model.

***
Next topic: [Downloading Attachments](Downloading-Attachments)