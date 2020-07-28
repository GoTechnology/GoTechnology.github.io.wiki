The API for hub2 uses OAuth2 authentication, and requires a valid Access Token to be sent with each request. To be able to use the API, we need to register your App with hub2 and assign the right permissions to make sure that your App can do what it needs to do.

hub2 supports two different types of API Client, which we call: 'Machine App' and 'User App', each of which is designed for a different use-case and authentication scenario.

**Machine Apps**

Machine Apps are those where there will not be an interactive user, and are best for server-server jobs which will run automatically, or other situations where there won't be a physical user able to sign in to the client. Machine Apps authenticate using the OAuth2 Client Credentials flow using a Client ID and Secret, and as such, they must be capable of securely storing the secret value. In this client type, permissions are assigned to the Machine App itself to control access to resources.

**User Apps**

User Apps are those where a user will be interactively signing in to the API Client, such as a mobile device. This kind of app authenticates using the OAuth2 Authorization Code flow to obtain an Access Token through a browser window displayed on the device. In this client type, permissions are based on the user signing in to the API Client, instead of being assigned to the client itself.

To get started, email the GoTechnology Software Support Team (GoTechnology.Support@woodplc.com) who will be able to register your App, after gaining authorisation from the Focal Points of the instance. Once complete, they'll provide you with further instructions, along with any required credentials for accessing the API.

***

Next topic: [Authenticating with the API](API-Authentication)