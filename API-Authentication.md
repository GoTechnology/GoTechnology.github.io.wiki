The hub2 REST API uses OAuth2 authentication to control access, which ensures that only authorised Apps and Users can use the API, and that access is restricted to a pre-defined subset of data. Each API request must include a Bearer token within the header of the request which must first be obtained from the GoTechnology ID Server. There are two supported flows for obtaining Access Tokens, the choice of which depends on the type of App [registered with GoTechnology Support](https://github.com/GoTechnology/GoTechnology.github.io/wiki/Registering-Your-App).

## Signing in with a Machine App
Machine Apps are typically used for server-server type Clients where there will not be an interactive user signing in. This type of App uses the OAuth2 Client Credentials flow to sign in.

To sign in to the API as a Machine App, the client should request an Access Token from the GoTechnology Identity Provider by sending a POST request to the Token Endpoint with the following parameters:

* **URI:** `https://id.qedi.co.uk/connect/token`
* **Method:** `POST`
* **Content-Type (header):** `application/x-www-form-urlencoded`
* **Authorization (header):** HTTP Basic Authentication (see note below)
* **Body:**
    * **grant_type:** `client_credentials`
    * **scope:** `hub2_api`

**Example Request**
```
POST https://id.qedi.co.uk/connect/token
Content-Type: application/x-www-form-urlencoded
Authorization: Basic dXNlcjpzZWNyZXQ=

grant_type=client_credentials&scope=hub2_api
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