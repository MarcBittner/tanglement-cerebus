
```markdown
# Secure Markdown Viewer with Google OAuth

A secure document viewing system that allows users to authenticate via Google Workspace OAuth and view markdown documents based on granular email/domain permissions. Users can read documents but cannot download the original files.

## 🔒 Security Features

- **Flexible Authentication** - Choose Google OAuth, static users, or both
- **Granular Authorization** - Per-document email and domain-based permissions
- **Server-Side Rendering** - Markdown converted to HTML on server, never exposed to client
- **Download Prevention** - No raw file access, disabled right-click, keyboard shortcuts blocked
- **Access Logging** - All document access attempts are logged
- **Session-Based** - Token verification on every API request

## 🚀 Quick Start

### Option 1: Static Users (No OAuth Setup Required)

**This is the fastest way to get started!**

1. Clone and install:
```bash
git clone <your-repo-url>
cd markdown-viewer

cd server && npm install
cd ../client && npm install


2. Configure for static users:

**server/.env:**
```env
USE_GOOGLE_AUTH=false
PORT=3001
NODE_ENV=development


**server/static-users.json:**
```json
[
  {
    "email": "admin@example.com",
    "name": "Admin User",
    "passwordHash": "8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918",
    "picture": ""
  }
]

(Password hash above is for password `"admin"`)

3. Run the app:
```bash
# Terminal 1
cd server && npm start

# Terminal 2
cd client && npm start


4. Sign in with `admin@example.com` / `admin`

📚 **See STATIC_USERS.md for detailed instructions on managing users and generating password hashes.**

### Option 2: Google OAuth Authentication

Follow the setup steps in the original README sections below for Google OAuth configuration.

## 📝 Adding Documents

### Single File Document

```bash
cd server/documents
mkdir my-document
cd my-document


Create `config.json`:
```json
{
  "title": "My Document",
  "description": "Document description",
  "allowedEmails": [
    "user@company.com",
    "*@company.com"
  ]
}


Create `content.md`:
```markdown
# My Document Title

Your markdown content here...


### Multiple File Document

Create `config.json`:
```json
{
  "title": "Project Documentation",
  "description": "Complete project documentation",
  "allowedEmails": ["*@company.com"],
  "files": [
    {"name": "overview.md", "title": "Overview"},
    {"name": "setup.md", "title": "Setup Guide"},
    {"name": "api.md", "title": "API Reference"}
  ]
}


Create multiple markdown files as specified in the files array.

## 🔐 Permission Configuration

### Specific Email
```json
{
  "allowedEmails": ["john.doe@company.com"]
}


### Domain-Wide Access
```json
{
  "allowedEmails": ["*@company.com"]
}


### Multiple Users
```json
{
  "allowedEmails": [
    "john.doe@company.com",
    "jane.smith@company.com",
    "admin@company.com"
  ]
}


### Mixed Permissions
```json
{
  "allowedEmails": [
    "*@company.com",
    "partner@external-company.com"
  ]
}


## 🛠️ Development

### Backend API Endpoints

- `GET /api/auth-config` - Get authentication configuration
- `POST /api/login` - Static user login
- `POST /api/verify-token` - Verify Google OAuth token
- `GET /api/documents` - List accessible documents
- `GET /api/documents/:id` - Get document content
- `GET /health` - Health check

## 📦 Deployment

See deployment guides in the full documentation.

## 🐛 Troubleshooting

See QUICK_START.md for common issues and solutions.

## 📄 License

MIT License
