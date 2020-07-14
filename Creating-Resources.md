Resources can be created in the hub2 API using the HTTP `POST` Method on the corresponding collection. The fields required in the body of the request will vary depending on the data type being created, and an example of the expected object model is shown in the Swagger documentation for each endpoint.

Once the record has been successfully created, the API will return a `Location` header which contains the location of the newly created resource.

### Example - Creating a Drawing
**Request**
```
POST https://my-instance.gotechnology.online/api/Drawing
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Content-Type: application/json
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e

{
  "Name": "My new Drawing",
  "Description": "Description of my Drawing",
  "DrawingTypeName": "ISO",
  "Revision": "A",
  "RevisionDate": "2017-05-13",
  "AreaName": "Flotel",
  "ModuleName": null
}
```

**Response**
```
201 Created
Location: https://my-instance.gotechnology.online/api/Drawing/My%20new%20Drawing

{
  "Name": "My new Drawing",
  "Description": "Description of my Drawing",
  "DrawingTypeName": "ISO",
  "Revision": "A",
  "RevisionDate": "2017-05-13",
  "AreaName": "Flotel",
  "ModuleName": null
}
```

### Reference Data
Some properties in the object model may refer to other items within the database. In the example above there are references to Drawing Type, Area and Module, and these items must already exist within the database or a validation error will be returned by the server.

***
Next topic: [Updating Resources](Updating-Resources)