

## Error Handling

All API errors return a consistent JSON shape.

```json
{
  "error": {
    "code": "ITEM_NOT_FOUND",
    "message": "Item 42 does not exist",
    "details": { "itemId": 42 },
    "requestId": "req-a1b2c3d4"
  }
}
```

### HTTP Status Mapping
| Status | Code | Meaning |
|--------|------|---------|
| 400 | VALIDATION_ERROR | Bad request body |
| 401 | UNAUTHORIZED | Missing/invalid token |
| 403 | FORBIDDEN | No permission |
| 404 | NOT_FOUND | Resource missing |
| 409 | CONFLICT | Duplicate/state conflict |
| 422 | UNPROCESSABLE | Semantic validation failed |
| 429 | RATE_LIMITED | Too many requests |
| 500 | INTERNAL_ERROR | Server-side failure |
