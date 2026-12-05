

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


## Preventing Connection Leaks

A leaked connection eventually exhausts the pool → all requests hang.

### HikariCP Leak Detection
```yaml
spring:
  datasource:
    hikari:
      leak-detection-threshold: 60000  # Log if held > 60s
```

### What a leak looks like
```
WARN  [HikariPool-1] Connection leak detection triggered for connection ...
  java.lang.Exception: Connection stack trace
    at com.example.Repo.findAll(Repo.java:42)
    ...
```

### Common Causes
1. ❌ Manual `Connection c = dataSource.getConnection()` without try-with-resources
2. ❌ Streaming ResultSet not closed
3. ❌ Transaction `@Transactional` on very slow operations
4. ✅ **Fix**: Use Spring Data JPA — it manages connections for you

### Verify pool health
`/actuator/health` shows `db` status. `hikaricp_connections_active` metric.
