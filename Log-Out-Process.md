The [LogOut](https://github.com/crypterium-com/api-vault/blob/main/Authorization/signout.md) method provides a mechanism for securely terminating a user session and invalidating temporary tokens issued during authentication. This process is crucial to prevent potential misuse and ensure the security of active user sessions.

> 💡 **Log Out Process**

1. The client initiates a request directed to the **SignOut** [POST /signout](https://github.com/crypterium-com/api-vault/blob/main/Authorization/signout.md) endpoint. Automatically, the necessary tokens are provided:

   - `access_token`: This token serves as a key for the client to gain access to secured resources.

   - `refresh_token`: A special key that allows the client, whether it's an API or service, to obtain new access tokens without requiring the user to undergo a complete sign-in process.

2. Upon receiving the logout request, the server processes it, leading to the invalidation of the provided tokens and the deauthorization of the user.

3. Upon completion of the logout process, the client loses access to secured resources, and the user session concludes.

This mechanism ensures meticulous control over active sessions, mitigates against unauthorized access post-logout, and guarantees the secure termination of user sessions within the system.

To continue using the system, the client needs to perform [reauthorization](https://github.com/crypterium-com/api-vault/blob/main/Authorization/signin.md).

![](https://files.readme.io/0dcc41c-logo.png)