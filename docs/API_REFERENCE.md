# API Reference

All endpoints are secured and require authentication via bearer token stored in the `Authorization` header.

## Authentication Flow
1. Obtain a token via `/tokens` endpoint
2. Include token in Authorization header: `Authorization: Bearer <token>`
3. Token must be valid, not expired, and bound to client's IP
4. Token must have appropriate scope

## Common HTTP Headers
- `Authorization`: Bearer token
- `x-forwarded-for`: Used for IP binding
- `x-real-ip`: Used as fallback for IP binding
- `Content-Type`: application/json

## Header Validation
All requests are validated before processing:
1. Authentication header format
2. Token validity (exists, not expired)
3. IP binding validation
4. Scope permissions check

## Error Responses
Consistent error format:
```json
{
  "success": false,
  "error": "Message"
}
```
HTTP Status Codes:
- 200 - Success
- 201 - Created
- 400 - Bad Request
- 401 - Unauthorized
- 403 - Forbidden
- 404 - Not Found
- 429 - Too Many Requests
- 500 - Internal Server Error

## Rate Limiting Response Headers
- `X-RateLimit-Limit`: Maximum allowed requests in window
- `X-RateLimit-Remaining`: Requests remaining in current window
- `X-RateLimit-Reset`: When the window resets
- `Retry-After`: Seconds to wait before retrying

## Token Fields
Tokens have the following fields:
- `id`: UUID or object identifier
- `name`: User-provided name (max 100 chars)
- `rawToken`: The actual secret key (available immediately after creation)
- `displayPrefix`: First 12 chars of key
- `expiresAt`: Expiration date or null
- `scopes`: Array of permitted operations
- `ipAddress`: IP address binding (may be empty)

## Timestamp Format
All timestamps in RFC 3339 format: `YYYY-MM-DDTHH:mm:ss.sssZ`

## Scopes
Available scopes:
- `read:secrets` - Read plaintext secrets
- `write:secrets` - Read, create, update, delete secrets
- `admin` - Special administrative functions

> **Only tokens with appropriate scopes can access specific endpoints.**

## Endpoint List

### envs - Environment Management
| Endpoint | Method | Scope | Description |
|----------|--------|-------|-------------|
| `/` | POST | `write:secrets` | Create environment |
| `?environment=XYZ` | POST | `write:secrets` | Create specific environment |
| `?environment=XYZ` | GET | `read:secrets` | List environments by environment name |
| `?project=XYZ` | DELETE | `write:secrets` | Delete environment and cascade to project if empty |

### projects - Project Management
| Endpoint | Method | Scope | Description |
|----------|--------|-------|-------------|
| `/` | POST | `admin` | Create new project |
| `/{projectId}/members` | GET | `read:secrets` or `write:secrets` | List members |
| `/{projectId}/members` | POST | `write:secrets` | Add member |
| `/{projectId}/members/:email` | DELETE | `write:secrets` | Remove member |

### tokens - Token Management
| Endpoint | Method | Scope | Description |
|----------|--------|-------|-------------|
| `/` | POST | `write:secrets` | Create token (requires admin scope or special key) |
| `/` | GET | `read:secrets` | List user's tokens |
| `/:id` | DELETE | `write:secrets` | Delete token |

### activity - Activity Logging
| Endpoint | Method | Scope | Description |
|----------|--------|-------|-------------|
| `/activity/:projectId` | GET | `read:secrets` | Get activity logs for project |
| `/activity` | POST | `write:secrets` | Log custom events |

## Error Handling

### Standard Error Format
```json
{
  "success": false,
  "error": "Description of error"
}
```

### Specific Error Cases
| Error | HTTP Status | When Occurs |
|-------|-------------|-------------|
| Invalid token | 401 | Missing/expired/invalid token |
| Invalid scope | 403 | Token lacks required scope |
| Invalid IP binding | 403 | Token bound to different IP |
| Project not found | 404 | Project ID doesn't exist |
| User not found | 404 | Invited email not found |
| Already exists | 400 | Creating duplicate token/project |
| Rate limit exceeded | 429 | >100 requests/minute |

## Rate Limiting Response Headers
```
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
Retry-After: 1
```

### Retry Logic
- Resend requests after `Retry-After` seconds
- Exponential backoff recommended
- Respect `Retry-After` value
- Maintain retry count in dashboard UI

## Bulk Operations
While not directly exposed via API:
- **Secret bulk pulls**: Fetch multiple secrets in one API call
- **Full project snapshots**: Download entire project states
- **Activity bulk export**: Download activity logs as CSV

> These are accessed via:
> - `/api/v1/projects/{projectId}/download`
> - `/api/v1/secrets/bulk-pull
> - `/api/v1/activity/export`

## Security Risks Mitigation

| Risk | Mitigation |
|------|------------|
| Token theft | IP binding prevents use on different machines |
| Data breach | Zero-knowledge encryption prevents decryption |
| Brute force attacks | Rate limiting blocks repeated attempts |
| Unauthorized access | Scope verification blocks unauthorized operations |
| Tampered requests | Zod schema validation blocks invalid inputs |
| Stale credentials | Expiration dates require renewal |