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

## Signing in with a User App
User Apps authenticate using the OAuth2 Authorization Code flow, and are intended for situations where a user will sign in to a device which then queries the API, for example mobile apps.

The sequence of requests and responses for the Authorization Code flow are more complicated than the Machine App example above, however a good description [can be found here](https://developer.okta.com/blog/2018/04/10/oauth-authorization-code-grant-type). Since the primary use-case for this authentication flow is intended to be Mobile Apps (which are usually unable to securely store a secret), it is necessary for API Clients to use the [PKCE extension](https://www.oauth.com/oauth2-servers/pkce/) to help protect the Access Token request during the code exchange process.

In most cases, it is recommended that developers use a well established 3rd Party library to handle this authentication flow, such as [IdentityModel.OidcClient](https://github.com/IdentityModel/IdentityModel.OidcClient.Samples) for .Net. Most development frameworks have libraries for OAuth2 authentication, which handle all of the interactions with an Identity Provider, and these should be used where possible.

***

Next topic: [Setting a Level Header](API-Level-Header)