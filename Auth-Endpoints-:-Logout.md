# Auth Endpoints - Logout

### /auth/logout

##### POST
 * A POST request to this endpoint will handle logging out a user. The router removes the user's sessionID from redis and destroy's the user's session.