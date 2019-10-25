The hub2 REST API uses the OAuth2 protocol to control access, which ensures that authorised Apps only have access to a pre-defined subset of data without the need for the server to manage user credentials. At present, the only authentication flow supported by hub2 is the Client Credentials flow which is designed for Machine-Machine communication and requires that a client App is capable of maintaining a secret key.

To sign in to the API, the client App should request an Access Token from the qedi Identity Provider by sending a POST request to the Token Endpoint with the following parameters:

* **URI:** `https://id.qedi.co.uk/connect/token`
* **Method:** `POST`
* **Content-Type (header):** `application/x-www-form-urlencoded`
* **Authorization (header):** HTTP Basic Authentication (see note below)
* **Body:**
    * **grant_type:** `client_credentials`
    * **scope:** _Scope registered by qedi_

**Example Request**
```
POST https://id.qedi.co.uk/connect/token
Content-Type: application/x-www-form-urlencoded
Authorization: Basic dXNlcjpzZWNyZXQ=

grant_type=client_credentials&scope=MyInstance_API
```
**Example Response**
```
{
    "access_token": "eyJhbGciOiJSUzI1Ni...",
    "expires_in": 3600,
    "token_type": "Bearer"
}
```
Each Access Token is valid for 1 hour, after which the API will return a `401 - Unauthorized` response, and a new token should be requested.

### HTTP Basic Authentication
Many API Client libraries will automatically handle HTTP Basic Authentication, however if not, it's simple to use manually. The Client ID and Client Secret should be combined (separated by a : character) and then that value is 'Base64 Encoded'. For example:

`base64("user:secret")` => `dXNlcjpzZWNyZXQ=`

***

Next topic: [Setting a Level Header](API-Level-Header)