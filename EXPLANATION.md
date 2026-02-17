# Bug Explanation

## What was the bug?
The `HttpClient` class failed to refresh the authentication token when `oauth2Token` was set to a plain object (e.g. from local storage or deserialization) instead of an instance of the `OAuth2Token` class.

## Why did it happen?
The code used `instanceof OAuth2Token` to check if the token was valid. A plain object with the correct shape (`{ accessToken: '...', expiresAt: ... }`) fails this check. However, the logic for *refreshing* the token only checked `!this.oauth2Token` (falsy check) or `(instanceof ... && expired)`. Since a plain object is truthy but not an instance, it bypassed the refresh logic but also failed the subsequent `instanceof` check for setting the header, resulting in no Authorization header being sent.

## Why does your fix solve it?
I added a check `!(this.oauth2Token instanceof OAuth2Token)` to the refresh condition. This ensures that if we have a token-like object that isn't a proper instance (invalid state), we treat it as invalid and trigger a refresh to get a fresh, valid `OAuth2Token` instance.

## One realistic case / edge case your tests still don’t cover
The current implementation checks for token expiration based on the client system's clock (`Date.now()`). If the client's clock is significantly skewed (behind the server's clock), the client might think the token is still valid when it has actually expired on the server. The tests don't cover this distributed system timing issue or handling of 401 Unauthorized responses from the server.
