---
title: Register Domain
icon: lucide/plus-circle
---

# Register Domain / Create Record

{{ badge_path("POST", "/api/domain") }}

Registers a new domain or creates a DNS record under your account.

---

## Authentication

- **Header**: `Authorization: Bearer <API_KEY>`
- **Required Intent**: `register`

---

## Request Body

| Field    | Type             | Required | Description                                                                                                                         |
| :------- | :--------------- | :------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| `domain` | string           | **Yes**  | Fully qualified domain name to register (e.g. `example.eepy.page`).                                                                 |
| `type`   | string           | **Yes**  | DNS record type: `"A"`, `"AAAA"`, `"CNAME"`, or `"TXT"`.                                                                            |
| `values` | array of strings | **Yes**  | Record target value(s). For `A`, IPv4 addresses; for `AAAA`, IPv6 addresses; for `CNAME`, valid hostnames; for `TXT`, text strings. |

!!! note
    Hierarchy requirements: To register a multi-level subdomain like `dev.example.eepy.page`, your account must already own the parent domain `example.eepy.page`.

---

## Request Examples

=== "Python"

    ```python
    import requests

    headers = {
        "Authorization": "Bearer YOUR_API_KEY",
        "Content-Type": "application/json"
    }
    payload = {
        "domain": "example.eepy.page",
        "type": "A",
        "values": ["198.51.100.25"]
    }

    response = requests.post("https://api.eepy.page/api/domain", headers=headers, json=payload)
    print(response.status_code)
    ```

---

## Responses

### 200 OK

Domain registered and DNS record created successfully.

### 400 Bad Request

The provided domain name, record type, or record value is invalid.

```json
{
  "error": "DOMAIN_INVALID_RECORD_TYPE",
  "message": "Invalid DNS record type MX.",
  "params": {
    "type": "MX"
  }
}
```

### 401 Unauthorized

The API key is missing or invalid (`INVALID_API_KEY`).

### 403 Forbidden

Missing `register` intent (`API_KEY_MISSING_PERMISSION`), unowned base TLD (`TLD_NOT_OWNED`), or missing parent subdomain (`PARENT_DOMAIN_REQUIRED`).

```json
{
  "error": "PARENT_DOMAIN_REQUIRED",
  "message": "You need to own example.eepy.page before registering dev.example.eepy.page.",
  "params": {
    "required_domain": "example.eepy.page",
    "domain": "dev.example.eepy.page"
  }
}
```

### 409 Conflict

Your account has reached its domain quota (`DOMAIN_LIMIT_REACHED`), or the domain is already registered (`DOMAIN_ALREADY_EXISTS`), reserved (`DOMAIN_RESERVED`), or unavailable (`DOMAIN_UNAVAILABLE`).

```json
{
  "error": "DOMAIN_ALREADY_EXISTS",
  "message": "Domain is already registered.",
  "params": {
    "domain": "example.eepy.page"
  }
}
```

### 503 Service Unavailable

Upstream DNS service error (`DNS_SERVICE_ERROR`).
