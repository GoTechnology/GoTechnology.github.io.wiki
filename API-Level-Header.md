Data within hub2 is organised into five levels of hierarchy to allow shared references to be re-used across organisations and each request made to the hub2 API must include a header: `X-GoTechnology-Level` which directs the request to a particular part of the database. 

When web users sign in to hub2 they are asked to pick a level scope to work within, and the Level Header is the equivalent of this choice for API clients.

The easiest way to find the correct Level ID to use in the header is to sign in to the web application, and navigate to the page: Admin > Level E, then click the desired level in the list of results. The address of the page will include the Level ID at the end, for example:

`/LevelE/View/dcf8dfb9-731f-4b35-b51a-1813d76bd54e`

Alternatively, contact the GoTechnology Software Support Team (GoTechnology.Support@woodplc.com) who will be able to help you choose the correct Level Header.

The ID can then be added to requests, as the header `X-GoTechnology-Level`.

**Request**
```
GET https://my-instance.gotechnology.online/api/Discipline/E
Authorization: Bearer eyJhbGciOiJSUzI1Ni...
Accept: application/json
X-GoTechnology-Level: dcf8dfb9-731f-4b35-b51a-1813d76bd54e
```

***

Next topic: [Making Requests](Making-API-Requests)