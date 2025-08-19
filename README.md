# TaskEarnApp

Microtask earning app (Frontend: React + Vite, Backend: Express.js)

## 🚀 Local Development

### 1. Start Backend
```bash
cd server
npm install
node src/server.js
```
API runs on: `http://localhost:3000/api`

### 2. Start Frontend (Dev Mode)
```bash
cd client
npm install
npm run dev
```
App runs on: `http://localhost:5173`

## 🌍 Deployment Guide

### Frontend → Vercel
1. `cd client`
2. `npm run build`
3. Push repo to GitHub
4. Deploy repo on Vercel (Framework = Vite)

### Backend → Render
1. Go to Render.com → New Web Service
2. Root = `server/`
3. Build command:
   ```bash
   npm install
   ```
4. Start command:
   ```bash
   node src/server.js
   ```

### Connect Frontend + Backend
Change `client/src/api.js`:
```js
const BASE = 'https://your-backend.onrender.com/api';
```
Rebuild & redeploy frontend.

✅ Done!
