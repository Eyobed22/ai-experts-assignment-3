## What was the bug?

`Client.request(..., api=True)` failed to apply or refresh authentication when `Client.oauth2_token` was a **dictionary** (e.g. `{"access_token": "stale", "expires_at": 0}`). As a result, the `Authorization` header was not set.

## Why did it happen?

The refresh logic only triggered when the token was:

- **Missing** (`None` or falsey), or  
- An **`OAuth2Token` instance** that was expired.

A non-empty dictionary is truthy but **not** an `OAuth2Token`, so it bypassed both checks.  
Additionally, the code only set the `Authorization` header when the token was an `OAuth2Token`, meaning dictionary tokens resulted in **no authentication header**.

## Why does the fix solve it?

The fix treats any token that is **not an `OAuth2Token`** (including dictionaries) as invalid for API requests and refreshes it.

After refresh, the token is converted to a valid `OAuth2Token`, ensuring the `Authorization` header is always set correctly.

## Edge case not covered by the tests

An `OAuth2Token` that is **valid at request start but expires during the request** (e.g., due to clock skew or long request time).

A production client would typically handle this by:

- refreshing the token slightly **before expiration**, or  
- **retrying the request** after receiving a `401` or `403` response.