# API Endpoints - Mementos

### /auth/login

##### POST
 * A POST request to this endpoint will handle logging in a user. The router authenticates users, checks to see if they already exist, and stores their sessionID in Redis.