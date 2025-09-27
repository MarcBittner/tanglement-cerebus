
```markdown
# Quick Start (5 Minutes)

## 1. Install
```bash
git clone <repo>
cd markdown-viewer
cd server && npm install
cd ../client && npm install


## 2. Configure Backend
```bash
cd server
echo "USE_GOOGLE_AUTH=false
PORT=3001" > .env

echo '[{"email":"admin@example.com","name":"Admin","passwordHash":"8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918","picture":""}]' > static-users.json


## 3. Configure Frontend
```bash
cd ../client
echo "REACT_APP_API_URL=http://localhost:3001/api" > .env


## 4. Run
```bash
# Terminal 1
cd server && npm start

# Terminal 2  
cd client && npm start


## 5. Sign In
- Open http://localhost:3000
- Email: `admin@example.com`
- Password: `admin`
