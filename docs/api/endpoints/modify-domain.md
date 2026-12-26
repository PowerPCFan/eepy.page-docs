---
title: Modify Record
icon: lucide/edit-3
---

# Modify Domain Record

{{ badge_path("PATCH", "/api/domain") }}

Updates the target values (e.g. IP address) or record type of an existing domain record.

---

## Authentication

- **Header**: `Authorization: Bearer <API_KEY>`
- **Required Intent**: `modify`
- **Domain Scope**: The target domain must be included in the API key's allowed domains list (or `*`).

---

## Request Body (`application/json`)

| Field      | Type             | Required | Description                                                                                                                       |
| :--------- | :--------------- | :------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| `domain`   | string           | **Yes**  | Fully qualified domain name to modify (e.g. `example.eepy.page`).                                                                 |
| `type`     | string           | **Yes**  | Target DNS record type (`"A"`, `"AAAA"`, `"CNAME"`, or `"TXT"`).                                                                  |
| `values`   | array of strings | **Yes**  | The updated values (e.g. `["203.0.113.88"]`).                                                                                     |
| `old_type` | string           | Optional | Current record type. Required if converting an existing record from one type to another (e.g. changing an `A` record to `CNAME`). |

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
        "values": ["203.0.113.88"]
    }

    response = requests.patch("https://api.eepy.page/api/domain", headers=headers, json=payload)
    print(response.status_code)
    ```

---

## Responses

### 200 OK

Record updated and applied to DNS immediately.

### 400 Bad Request

The record name or values are invalid (e.g., malformed IP address for type `A`).

```json
{
  "error": "DOMAIN_INVALID_RECORD_VALUE",
  "message": "Invalid value for A record.",
  "params": {
    "type": "A"
  }
}
```

### 401 Unauthorized

The API key is missing or invalid (`INVALID_API_KEY`).

### 403 Forbidden

The API key lacks the `modify` intent (`API_KEY_MISSING_PERMISSION`), the domain is outside its scope (`API_KEY_DOMAIN_OUT_OF_SCOPE`), or your account does not own the domain (`DOMAIN_NOT_OWNED`).

```json
{
  "error": "API_KEY_DOMAIN_OUT_OF_SCOPE",
  "message": "API key cannot do operations on requested domain.",
  "params": {
    "domain": "example.eepy.page"
  }
}
```

### 409 Conflict

A record of the requested new type already exists for this domain (`DOMAIN_ALREADY_EXISTS`).

```json
{
  "error": "DOMAIN_ALREADY_EXISTS",
  "message": "Domain is already registered with that record type.",
  "params": {
    "domain": "example.eepy.page"
  }
}
```

### 503 Service Unavailable

Upstream DNS service error (`DNS_SERVICE_ERROR`).
