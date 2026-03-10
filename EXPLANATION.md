# Breakdown
---

## What was the bug?

The bug was an unconsidered case where the token is a plain object, as defined by its type definition in [`httpClient.ts line:2`](./src/httpClient.ts#L2). This resulted in tokens of that type never being refreshed.
 
 
 ## Why did it happen?
The conditional statement in the ```request``` method in [```httpClient.ts```](./src/httpClient.ts#L21),checks for both null types and instance of Oauth2Token that are expired but fails to check for plain object type since both ```!this.oauth2Token``` and ```(this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)``` are false plain object can never be refreshed.


## Why does this fix solve it?
since we filtered out the instance check, i.e, ```!(this.oauth2Token instanceof OAuth2Token)```, as a separate part of the statement, we effectively made none-instances or plain object types truthy.


## Realistic case / edge cases the tests still don’t cover

- An edge-case that isn't covered in the tests includes a scenario where we have a valid ```OAuth2Token``` instance that is expired, that is one where the ```expiresAt``` value is in the past or less than ```Math.Floor(Date.now()/1000)```.
<br>
- When setting the headers at [`httpClient.ts line:17`](./src/httpClient.ts#L17) since JS passes objects by reference, it points to the original opts.headers object of the method caller, when we set the Authorization header with the token at [`httpClient.ts line:29`](./src/httpClient.ts#L29), it will inadvertently set the authorization token in the callers opts.headers object. This leads to the potential risk of exposing credentials when this opt.headers is reused as it will still carry the authorization header. 