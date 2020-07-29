This project is based on jwt token authentication. We have two tokens: access token and refresh token

**Access Token:**

An access token is valid until 1 hour. The user is authenticated until access token is valid. 

**Refresh Token:**

A refresh token is valid until 1 month. The user is unauthenticated or logout if not refresh token is identified. A refresh token is used to refresh the access token so that user stays login after access token is expired.

If both, refresh token and the access token is invalid or not found, then the user is logged out.

Tokens are stored in cookies for this project.