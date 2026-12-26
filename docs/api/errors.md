---
icon: lucide/alert-triangle
---

# Errors

When you make an API request, the eepy.page API returns an HTTP status code along with a response body. The body contains a stable Error code which you can match in your code to handle errors.

## Error Response Format

Errors are returned in JSON format:

```json
{
  "error": "DOMAIN_NOT_OWNED",
  "message": "You do not own the domain example.eepy.page.",
  "params": {
    "domain": "example.eepy.page"
  }
}
```

| Field     | Type   | Description                                                                               |
| :-------- | :----- | :---------------------------------------------------------------------------------------- |
| `error`   | string | Stable, machine-readable error code                                                       |
| `message` | string | Human-readable explanation of the error (currently English; backend localization planned) |
| `params`  | object | Relevant values for taking action or building human-readable messages (`{}` when empty)   |

For request validation errors (HTTP `400`), `params.fields` contains a sanitized list of invalid fields:

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Request validation failed.",
  "params": {
    "fields": [
      {
        "field": "body.domain",
        "type": "missing",
        "message": "Field required"
      }
    ]
  }
}
```

For rate limits (HTTP `429`), the response includes a `Retry-After` HTTP header as well as `params.retry_after` (in seconds):

```json
{
  "error": "RATE_LIMITED",
  "message": "Rate limit exceeded.",
  "params": {
    "retry_after": 42
  }
}
```

## HTTP Status Codes

| Status Code | Name                  | Typical Cause                                                                                                     |
| :---------- | :-------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **`200`**   | OK                    | Request completed successfully.                                                                                   |
| **`400`**   | Bad Request           | Invalid input, request validation failure (`VALIDATION_ERROR`), invalid domain/record/code, or bad request data.  |
| **`401`**   | Unauthorized          | Missing, invalid, or expired session token, API key, credentials, MFA code, backup code, or webhook token.        |
| **`403`**   | Forbidden             | Authenticated, but lacking permission, API scope, TLD ownership, domain ownership, or parent subdomain ownership. |
| **`404`**   | Not Found             | Requested resource or route was not found (e.g. missing domain `type` hint, user, domain, session, or API key).   |
| **`405`**   | Method Not Allowed    | HTTP method is not allowed on the requested endpoint.                                                             |
| **`409`**   | Conflict              | Domain already registered/unavailable/reserved, child subdomains prevent deletion, or account limit reached.      |
| **`429`**   | Too Many Requests     | Rate limit exceeded; retry after the interval in `Retry-After` / `params.retry_after`.                            |
| **`500`**   | Internal Server Error | Unexpected internal server error (no internal details leaked).                                                    |
| **`503`**   | Service Unavailable   | Upstream DNS (PowerDNS) failure, email delivery failure, or temporary service unavailability.                     |

## All Error Codes

Every possible value of the `error` field across the entire eepy.page API (59 total):

### General

| Error code            | Status | Description                                                                           |
| :-------------------- | :----- | :------------------------------------------------------------------------------------ |
| `BAD_REQUEST`         | `400`  | Malformed or invalid request (also used as the fallback for unknown 4xx HTTP errors). |
| `UNAUTHORIZED`        | `401`  | Authentication is required.                                                           |
| `FORBIDDEN`           | `403`  | Authenticated, but you do not have permission to perform this action.                 |
| `NOT_FOUND`           | `404`  | The requested resource or endpoint was not found.                                     |
| `METHOD_NOT_ALLOWED`  | `405`  | The HTTP method is not allowed on this endpoint.                                      |
| `CONFLICT`            | `409`  | The request conflicts with the current state of the resource.                         |
| `VALIDATION_ERROR`    | `400`  | Request body, header, or query failed schema validation (`params.fields`).            |
| `RATE_LIMITED`        | `429`  | Rate limit exceeded (`params.retry_after` and `Retry-After` header).                  |
| `INTERNAL_ERROR`      | `500`  | Unexpected internal server error (no internal details leaked).                        |
| `SERVICE_UNAVAILABLE` | `503`  | Service is temporarily unavailable (e.g. verification email could not be sent).       |

### Session/Auth

| Error code                     | Status | Description                                                                        |
| :----------------------------- | :----- | :--------------------------------------------------------------------------------- |
| `INVALID_SESSION`              | `401`  | Session token or refresh token is missing, invalid, or expired.                    |
| `SESSION_NOT_FOUND`            | `404`  | Target session does not exist.                                                     |
| `INVALID_CREDENTIALS`          | `401`  | Username/email and password do not match.                                          |
| `PASSWORD_LOGIN_UNSUPPORTED`   | `400`  | Account does not support password login.                                           |
| `USER_NOT_FOUND`               | `404`  | User account was not found.                                                        |
| `ACCOUNT_DISABLED`             | `403`  | Account has been disabled; contact support.                                        |
| `VERIFICATION_REQUIRED`        | `403`  | Account email must be verified before signing in.                                  |
| `UNAUTHORIZED_ORIGIN`          | `403`  | Request `Origin` header is not allowed for token refresh.                          |
| `INVALID_CAPTCHA`              | `400`  | Captcha verification failed.                                                       |
| `INVALID_USERNAME`             | `400`  | Username must be 3–32 characters using letters, numbers, underscores, and hyphens. |
| `USERNAME_TAKEN`               | `409`  | Username is already in use.                                                        |
| `EMAIL_ALREADY_IN_USE`         | `409`  | Email address is already registered.                                               |
| `DISPOSABLE_EMAIL_NOT_ALLOWED` | `400`  | Disposable email addresses are not permitted for signup.                           |

### MFA/Verification

| Error code            | Status | Description                                                           |
| :-------------------- | :----- | :-------------------------------------------------------------------- |
| `MFA_REQUIRED`        | `401`  | A valid two-factor authentication code is required.                   |
| `MFA_ALREADY_ENABLED` | `409`  | Two-factor authentication is already enabled.                         |
| `MFA_NOT_ENABLED`     | `400`  | Two-factor authentication is not enabled on this account.             |
| `MFA_CODE_REQUIRED`   | `400`  | Either `X-MFA-Code` or `X-Backup-Code` must be provided.              |
| `INVALID_MFA_CODE`    | `401`  | Provided two-factor authentication code is invalid.                   |
| `INVALID_BACKUP_CODE` | `401`  | Provided MFA recovery backup code is invalid.                         |
| `INVALID_CODE`        | `400`  | Provided verification, deletion, recovery, or redeem code is invalid. |
| `CODE_EXPIRED`        | `400`  | Verification code has expired.                                        |

### API Keys

| Error code                    | Status | Description                                                                                         |
| :---------------------------- | :----- | :-------------------------------------------------------------------------------------------------- |
| `INVALID_API_KEY`             | `401`  | The `Authorization: Bearer <key>` header was missing, malformed, or the API key is invalid/revoked. |
| `API_KEY_DOMAIN_OUT_OF_SCOPE` | `403`  | The API key is valid, but cannot perform operations on the requested domain (`params.domain`).      |
| `API_KEY_MISSING_PERMISSION`  | `403`  | The API key does not have the required intent (`params.permission`).                                |
| `API_KEY_LIMIT_REACHED`       | `409`  | Only one API key is allowed per account.                                                            |
| `API_KEY_NOT_FOUND`           | `404`  | Requested API key does not exist.                                                                   |

### Domains/DNS

| Error code                    | Status | Description                                                                               |
| :---------------------------- | :----- | :---------------------------------------------------------------------------------------- |
| `DOMAIN_TLD_REQUIRED`         | `400`  | Domain name must include a valid TLD.                                                     |
| `TLD_NOT_OWNED`               | `403`  | The account does not own the required base TLD (`params.tld`).                            |
| `INVALID_TLD`                 | `400`  | The provided TLD is not supported (`params.tld`).                                         |
| `DOMAIN_LIMIT_REACHED`        | `409`  | Your account has reached its domain or subdomain registration limit.                      |
| `DOMAIN_INVALID_NAME`         | `400`  | The provided domain name is invalid (`params.domain`).                                    |
| `DOMAIN_INVALID_RECORD_TYPE`  | `400`  | Unsupported DNS record type (`params.type`).                                              |
| `DOMAIN_INVALID_RECORD_VALUE` | `400`  | Record values are invalid for the specified record type (`params.type`).                  |
| `PARENT_DOMAIN_REQUIRED`      | `403`  | You must own `params.required_domain` before registering `params.domain`.                 |
| `DOMAIN_ALREADY_EXISTS`       | `409`  | Domain is already registered with that record type (`params.domain`).                     |
| `DOMAIN_RESERVED`             | `409`  | Domain name is reserved (`params.domain`).                                                |
| `DOMAIN_UNAVAILABLE`          | `409`  | Domain is not available (`params.domain`).                                                |
| `DOMAIN_NOT_OWNED`            | `403`  | The domain does not exist or your account does not own it (`params.domain`).              |
| `DOMAIN_NOT_FOUND`            | `404`  | The requested domain was not found (`params.domain`).                                     |
| `DOMAIN_TYPE_REQUIRED`        | `404`  | Record type could not be determined automatically; pass `?type=` (`params.domain`).       |
| `DOMAIN_HAS_SUBDOMAINS`       | `409`  | Cannot delete domain while child subdomains exist (`params.domain`, `params.subdomains`). |
| `DNS_SERVICE_ERROR`           | `503`  | Upstream PowerDNS service failure.                                                        |

### Invites/Referrals

| Error code                | Status | Description                                |
| :------------------------ | :----- | :----------------------------------------- |
| `INVITE_LIMIT_REACHED`    | `409`  | Account has reached its invite limit.      |
| `REFERRAL_ALREADY_EXISTS` | `409`  | Account already has a referral code.       |
| `REFERRAL_CODE_TAKEN`     | `409`  | Requested referral code is already taken.  |
| `INVALID_REFERRAL_CODE`   | `400`  | Referral code length or format is invalid. |

### Webhooks

| Error code                | Status | Description                                                 |
| :------------------------ | :----- | :---------------------------------------------------------- |
| `INVALID_WEBHOOK_PAYLOAD` | `400`  | Webhook payload is invalid JSON or missing required fields. |
| `INVALID_WEBHOOK_TOKEN`   | `401`  | Webhook verification token is missing or invalid.           |

### Admin

| Error code        | Status | Description                                |
| :---------------- | :----- | :----------------------------------------- |
| `USER_NOT_BANNED` | `409`  | Cannot reinstate a user who is not banned. |
