# Auth Endpoints - Signup

### /auth/signup

##### POST
 * A POST request to this endpoint will handle signing up a user. The router creates a new user in the db based on their email, sets the user's password and saves the user session in Redis.