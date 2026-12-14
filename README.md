# OAuth2 token refresh fix (TypeScript)

The TypeScript version of a take-home debugging task. The HTTP client in `src/httpClient.ts` accepts a token as an `OAuth2Token`, a plain object or nothing, but it only refreshed missing or expired `OAuth2Token` instances. A plain object token was never refreshed, so requests went out with stale credentials.

I changed the check so any token that isn't a valid `OAuth2Token` gets refreshed. The full write-up is in [EXPLANATION.md](EXPLANATION.md).

## Run the tests

```bash
npm install
npm test
```

Or with Docker:

```bash
docker build -t token-fix-ts .
docker run --rm token-fix-ts
```
