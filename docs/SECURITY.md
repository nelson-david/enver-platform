# Security Design

This document describes the security architecture and practices implemented in Enver.

## Threat Model

### Assets
- Encrypted secrets (environment variables)
- Decryption keys (stored as distributed shares)
- User credentials and authentication tokens
- API keys and project memberships

### Threat Actors
- **External attackers**: Attempting to steal secrets
- **Malicious insiders**: Users with legitimate access
- **Compromised tokens**: Stolen or leaked authentication
- **Network attackers**: MITM attacks on API communications

## Security Principles

### 1. Zero-Knowledge Architecture
- Server **never** stores plaintext secrets
- All encryption/decryption happens client-side
- Server only stores encrypted data and key shares

### 2. Defense in Depth
Multiple layers of security:
```
Client Library → Authentication → Authorization → Input Validation → Database
     ↑                ↑                ↑                  ↑           ↑
  Zero-Knowledge   Token Scopes    Rate Limiting    Zod Schemas   Connection
                   IP Binding      IP Validation    Sanitize      Pooling
```

### 3. Principle of Least Privilege
- Tokens have minimal required permissions
- Users only access resources they own/manage
- Admin functions require explicit admin scope

## Authentication & Authorization

### Token-Based Authentication
```typescript
// Token structure in Authorization header
Authorization: Bearer env_live_<28-character-key>
```

**Token Validation Flow**:
1. Extract and hash token from request
2. Query database for matching tokenHash
3. Check expiration date
4. Validate IP address binding ✓
5. Return user and scopes to request context

### Scope Enforcement
Available scopes:
- `read:secrets` - Read plaintext secrets
- `write:secrets` - Full CRUD on secrets
- `admin` - Manage members, scopes, tokens

**Scope Checking Middleware**:
```typescript
// Example: Write operations require write:secrets or admin
if (!tokenScopes.includes('write:secrets') && !tokenScopes.includes('admin')) {
  return c.json({ success: false, error: 'Forbidden' }, 403);
}
```

## Encryption Implementation

### Secret Storage
```typescript
// Key derivation
const key = HKDF_SHA256(masterSalt, iterationCount);

// Splitting key with Shamir's Secret Sharing
const shares = split(key, { total: 5, threshold: 3 });

// Store each share with associated environment
```

### Data Flow During Creation
1. User provides plaintext secret
2. Client encrypts and splits key into shares
3. Client sends ciphertext + shares to API
4. Server stores as-is (zero knowledge)

### Data Flow During Retrieval
1. CLI obtains stored shares for environment
2. CLI reconstructs key from shares
3. CLI decrypts ciphertext locally

## Rate Limiting

### Configuration
- **Window**: 60 seconds
- **Maximum requests**: 100 per IP
- **Key**: IP address (or user ID if authenticated)

### Response Headers
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1624789200
Retry-After: 10
```

## IP Binding

### Purpose
Prevents token theft across network boundaries.

### Implementation
```typescript
// Token stores IP address at creation
ipAddress: c.req.header('x-forwarded-for') || c.req.header('x-real-ip')

// Every request validates IP
if (apiToken.ipAddress !== requestIp) {
  return c.json({ success: false, error: 'Invalid IP' }, 403);
}
```

### Edge Cases
- **Trusted proxies**: Use X-Forwarded-For header
- **Cloud deployments**: Configure trusted IPs
- **Developer machines**: Use localhost or specific IPs

## Input Validation

### Zod Schemas for All Inputs
Every API endpoint validates:
```typescript
const createSecretSchema = z.object({
  name: z.string().min(1),
  environment: z.enum(['PRODUCTION', 'STAGING', 'DEVELOPMENT']),
  // ... other fields
});
```

### Common Validation Patterns
- String length limits
- Enum restrictions
- Email format validation
- ObjectId validation
- No script injection patterns

## Audit Logging

### Logged Events
- Token creation/deletion
- Secret creation/update
- Member additions/removals
- Project creation/deletion

### Log Structure
```json
{
  "projectId": "project-id",
  "userId": "user-id",
  "action": "SECRET_CREATED",
  "details": "Environment production created by user@example.com",
  "createdAt": "2026-08-12T10:30:00Z"
}
```

## Database Security

### Connection Pooling
- Max connections: 10
- Min connections: 2
- Timeout settings: Prevent connection exhaustion

### Indexing Strategy
```javascript
// Secret shares - fast lookup by project
{ projectId: 1, environment: 1 }

// API Tokens - fast lookup by hash
{ tokenHash: 1 }

// Projects - fast lookup by ID
{ projectId: 1 }
```

### Data Protection
- No plain-text fields
- Encrypted tokens
- Sessionless authentication (stateless)

## Deployment Security

### Environment Variables Required
- `DATABASE_URI` - MongoDB connection string
- `JWT_SECRET` - JWT signing key
- `RATE_LIMIT_MAX` - Custom rate limit
- `CORS_ORIGINS` - Allowed origins

### Recommended Settings
```bash
# Production environment
DATABASE_URI=mongodb://user:pass@host:27017/enver
NODE_ENV=production
PORT=3000
CORS_ORIGINS=https://yourdomain.com
```

## Incident Response

### Detection
- Rate limit violation logs
- IP mismatch events
- Failed authentication attempts
- Unauthorized access attempts

### Response
1. Block suspicious IPs temporarily
2. Alert security team
3. Review audit logs
4. Implement additional protections

## Security Best Practices

### For Developers
- Never log sensitive data
- Validate all inputs
- Use parameterized queries
- Keep dependencies updated
- Follow security-focused code reviews

### For Users
- Use strong, unique passwords
- Enable 2FA when available
- Rotate tokens regularly
- Monitor audit logs
- Report security issues via proper channels