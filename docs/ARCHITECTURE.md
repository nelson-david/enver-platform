# Enver Architecture Overview

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        ENVER PLATFORM                              │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────┐    ┌──────────┐    ┌──────────┐                 │
│  │  CLI     │    │  Server  │    │  Client  │                 │
│  │  (enver) │    │ (Hono)   │    │ (Next.js)│                 │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘                 │
│       │             │               │                         │
│       └─────────────┼───────────────┘                         │
│                     │                                         │
│              ┌──────┴──────┐                                    │
│              │   Client    │                                    │
│              │  Database   │                                    │
│              │  (MongoDB)  │                                    │
│              └─────────────┘                                    │
└─────────────────────────────────────────────────────────────────┘
```

## Component Architecture

### 📋 CLI (Command Line Interface)
- **Purpose**: Terminal-based secrets management
- **Location**: `/cli/`
- **Packages**: Envs, Auth, Projects
- **Features**:
  - Login with API token
  - Pull/Push secrets
  - Environment management

### 🛡️ Backend (Server)
- **Purpose**: Secure API gateway with zero-knowledge encryption
- **Location**: `/server/`
- **Framework**: Hono.js
- **Packages**:
  - `auth/` - Token-based authentication with IP binding
  - `secrets/` - Secret encryption/decryption (Shamir's Secret Sharing)
  - `envs/` - Environment management endpoints
  - `projects/` - Project creation and management
  - `members/` - Team member management
  - `tokens/` - API token generation and validation
  - `activity/` - Audit logging

### 🎨 Frontend (Client)
- **Purpose**: Web-based dashboard and admin panel
- **Location**: `/client/`
- **Framework**: Next.js App Router
- **Packages**:
  - `dashboard/` - Main secrets dashboard
  - `settings/` - Account and API token management
  - `components/` - Shared UI components
  - `features/` - Feature-specific modules

## Data Flow

### Secret Creation Flow
1. CLI sends {name, environment, ciphertext, shares} to API
2. Server stores ciphertext and shares in MongoDB
3. Server creates project if doesn't exist
4. Returns success with project/environment info

### Secret Retrieval Flow
1. CLI authenticates with token (IP-bound)
2. API validates token scope and IP
3. Server retrieves shares for environment
4. Client reconstructs key and decrypts locally

## Database Schema

```javascript
Collection: secretShares
  - _id: ObjectId
  - projectId: String (indexed)
  - environment: String (PRODUCTION|STAGING|DEVELOPMENT)
  - share: String
  - createdAt: Date

Collection: projects
  - _id: ObjectId
  - projectId: String (unique)
  - ownerId: ObjectId
  - members: [{userId: ObjectId, role: String}]
  - createdAt: Date

Collection: apiTokens
  - _id: ObjectId
  - userId: ObjectId
  - name: String
  - tokenHash: String (SHA-256)
  - displayPrefix: String
  - scopes: [String] (read:secrets, write:secrets, admin)
  - expiresAt: Date
  - ipAddress: String
```

## Communication Protocols

### API Endpoints
All endpoints are under `/api/v1/`:

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/envs` | Bearer token | Create environment |
| GET | `/envs` | Bearer token | List environments |
| GET | `/envs/share/:projectId` | Bearer token | Get shares for CLI |
| DELETE | `/envs/:projectId?environment=X` | Bearer token | Delete environment |
| POST | `/projects` | Clerk session | Create project |
| GET | `/projects/:projectId/members` | Bearer token | Get members |
| POST | `/projects/:projectId/members` | Bearer token | Add member |
| DELETE | `/projects/:projectId/members/:email` | Bearer token | Remove member |
| POST | `/tokens` | Bearer token | Create token |
| GET | `/tokens` | Bearer token | List tokens |
| DELETE | `/tokens/:id` | Bearer token | Delete token |

## Security Architecture

1. **Zero-Knowledge**: Server never stores plaintext secrets
2. **Shamir's Secret Sharing**: Encryption keys split into multiple shares
3. **IP Binding**: Tokens only work from registered IPs
4. **Scope Enforcement**: Token-limited permissions
5. **Rate Limiting**: 100 requests/minute/IP
6. **Audit Logging**: All operations logged