#OpenID Connect & OAuth
   OAuth 2 and OpenID Connect are fundamental to securing your APIs. OAuth 2 is an authorization protocol which grants access to resources.Using OAuth2 we can control the access of resources if the web application wants to access the user profile information , OAuth2 will have complete control over the access of resources.There are four roles provided by OAuth2:
   **Resource server
   **Resource owner
   **Client
   **Authorization server
Steps for OAuth 2: 
   **The resource owner grants the client access to a resource.
   **The client presents the grant to the authorization server.
   **The authorization server validates the grant and issues an access token to the client.
   **The client presents the token to the resource server.
   **The resource server returns the resource.

The access token is a credential that represents the authorization. Tokens are generally invisible to the client, but the resource server knows how to validate them. 
Eventhough OAuth 2 is an authorization protocol, it can be used to build an authentication protocol. It treats the user's identity as a resource.The identity provider (IDP) acts as both authorization server and resource server.
  **The user authenticates with the IDP
  **The user authorizes the client to get the user’s profile from the IDP. 
  **The client gets an OAuth access token from the IDP.
  **The client uses this token to request the user profile.

OpenID Connect is an authentication protocol built on top of OAuth 2, and was designed to solve some of the problems with using OAuth 2 for authentication.

OpenID Connect defines three flows:

   **Authorization code flow
     Returns an authorization code. The client can exchange this for an ID token and access token.The user agent does not see the tokens, which protects against malicious user agents.The authorization server can authenticate the client.
   **Implicit flow
Returns the access token and ID token directly.As with OAuth 2, implicit flow is intended for clients implemented entirely in script.The client is identified by the redirect URI, not by a client secret.
  **Hybrid flow
Combines aspects of the other two flows.Can return an access token and/or ID token directly.
Also returns an authorization code, which the client can exchange for an access token or ID token.
Google OAuth2 steps: http://django-social-auth.readthedocs.io/en/latest/backends/google.html 