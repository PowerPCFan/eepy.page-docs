---
title: Delete Domain
icon: lucide/trash-2
---

# Delete Domain Record

{{ badge_path("DELETE", "/api/domain") }}

Deletes a domain or a specific DNS record.

---

## Authentication

- **Header**: `Authorization: Bearer <API_KEY>`
- **Required Intent**: `delete`
- **Domain Scope**: The target domain must be included in the API key's allowed domains list (or `*`).

---

## Query Parameters

| Parameter | Type   | Required | Description                                                                                                                                |
| :-------- | :----- | :------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| `domain`  | string | **Yes**  | Fully qualified domain name to delete.                                                                                                     |
| `type`    | string | Optional | Specific record type to delete (`A`, `AAAA`, `CNAME`, `TXT`). If omitted, the server looks up the user's active record type automatically. |

!!! warning
    A domain cannot be deleted if active subdomains exist underneath it. For example, if you have `api.example.eepy.page`, you must delete `api.example.eepy.page` before you can delete `example.eepy.page`.

---

## Request Examples

=== "curl"

    ```bash
    curl -X DELETE "https://api.eepy.page/api/domain?domain=example.eepy.page&type=A" \
      -H "Authorization: Bearer YOUR_API_KEY"
    ```

=== "Python"

    ```python
    import requests

    headers = {"Authorization": "Bearer YOUR_API_KEY"}
    params = {"domain": "example.eepy.page", "type": "A"}

    resp = requests.delete("https://api.eepy.page/api/domain", headers=headers, params=params)
    print(resp.status_code)
    ```

---

## Responses

### 200 OK

Domain deleted successfully.

### 401 Unauthorized

The API key is missing or invalid (`INVALID_API_KEY`).

### 403 Forbidden

The API key lacks the `delete` intent (`API_KEY_MISSING_PERMISSION`), the domain is outside its scope (`API_KEY_DOMAIN_OUT_OF_SCOPE`), or the domain does not exist / is not owned (`DOMAIN_NOT_OWNED`).

```json
{
  "error": "API_KEY_DOMAIN_OUT_OF_SCOPE",
  "message": "API key cannot do operations on requested domain.",
  "params": {
    "domain": "example.eepy.page"
  }
}
```

### 404 Not Found

Record type could not be automatically determined. Provide the `type` query parameter explicitly (`DOMAIN_TYPE_REQUIRED`).

```json
{
  "error": "DOMAIN_TYPE_REQUIRED",
  "message": "Domain type could not be fetched. Please specify it manually with the `type` query param.",
  "params": {
    "domain": "example.eepy.page"
  }
}
```

### 409 Conflict

Subdomains still exist under this domain. Subdomains must be deleted first (`DOMAIN_HAS_SUBDOMAINS`).

```json
{
  "error": "DOMAIN_HAS_SUBDOMAINS",
  "message": "Cannot delete domain while subdomains exist (api.example.eepy.page). Please delete subdomains first.",
  "params": {
    "domain": "example.eepy.page",
    "subdomains": ["api.example.eepy.page"]
  }
}
```
