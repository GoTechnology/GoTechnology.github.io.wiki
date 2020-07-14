To update a resource, use the HTTP `PATCH` Method. The API uses the JSON Patch standard defined in [RFC 6902](https://tools.ietf.org/html/rfc6902) which allows an API client to provide a set of instructions to tell the server how to update a resource. The `PATCH` method should be used on a single resource identified by name e.g. `/api/SubSystem/SS-045`.

### Example - Updating a Drawing
**Request**
```
PATCH https://my-instance.gotechnology.online/api/Drawing/DG-1498A
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Content-Type: application/json-patch+json
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e

[
    {"op":"replace", "path":"Revision", "value":"B"},
    {"op":"replace", "path":"RevisionDate", "value":"2018-02-20"}
]
```

**Response**
```
204 No Content
```

### Example - Updating by copying values
JSON Patch can also be used to carry out other operations on records, such as copying values from other fields.

**Request**
```
PATCH https://my-instance.gotechnology.online/api/JobCard/JC123
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Content-Type: application/json-patch+json
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e

[
    { "op": "copy", "from": "StartDate", "path": "EndDate" }
]
```

**Response**
```
204 No Content
```
### Example - Updating by removing a list value
JSON Patch can remove items from a list if the request contains the position of the item in the list to remove. To obtain the position of the item in the list, you can send a GET request to the Item. All lists are ordered alphabetically.

In order to ensure the validity of the item you are removing, we recommend you use the 'Test' operation when patching list data. In the following example, if the value of the sub system is not equal to Sy01, the remove operation will not be carried out. An important thing to note is that you can have more than one Test operation in a single patch payload, but if any one of those Tests fail, then the entire Patch will not be applied.
**Request**
```
PATCH https://my-instance.gotechnology.online/api/Tag/Tag01
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Content-Type: application/json-patch+json
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e

[
    { "op": "test", "path": "SubSystems/0", value:"Sy01" }
    { "op": "remove", "path": "SubSystems/0" }
]
```

**Response**
```
204 No Content
```

### Example - Updating by adding a list value
JSON Patch can insert items into an list. When adding, you can use the "-" character to insert a record at the end of a list, as you do not have to worry about ordering here.

**Request**
```
PATCH https://my-instance.gotechnology.online/api/Tag/Tag01
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Content-Type: application/json-patch+json
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e

[
    { "op": "add", "path": "SubSystems/-", "value": "AL-045-502" }
]
```

**Response**
```
204 No Content
```
### Example - Updating by replacing a list value
JSON Patch can replace an item in a list if the request contains the position of the item in the list to replace.

**Request**
```
PATCH https://my-instance.gotechnology.online/api/Tag/Tag01
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Content-Type: application/json-patch+json
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e

[
    { "op": "replace", "path": "SubSystems/0", "value": "AL-045-501" }
]
```

**Response**
```
204 No Content
```
For a full list of operations supported by JSON Patch, please visit [JsonPatch.com](jsonpatch.com)
***

Next topic: [Deleting Resources](Deleting-Resources)