
```markdown
# Static Users Authentication Guide

Complete guide for setting up email/password authentication without Google OAuth.

## Quick Setup

1. Create `server/static-users.json`:
```json
[
  {
    "email": "user@example.com",
    "name": "User Name",
    "passwordHash": "a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3",
    "picture": ""
  }
]


2. Set `USE_GOOGLE_AUTH=false` in server/.env

3. Restart server

## Generating Password Hashes

```bash
node -e "console.log(require('crypto').createHash('sha256').update('your-password').digest('hex'))"


## Common Password Hashes (Testing Only)

- `123` → `a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3`
- `admin` → `8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918`
- `password` → `5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8`

⚠️ **Never use these in production!**

## User Management Script

Create `server/manage-users.js` - see full guide in documentation.
