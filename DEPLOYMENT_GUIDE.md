# Fashion E-Commerce Deployment Guide

## Overview
This guide provides step-by-step instructions to deploy the Fashion E-Commerce application with:
- **Frontend**: Netlify (React + Vite)
- **Backend**: Render (Node.js + Express)
- **Database**: MongoDB Atlas

---

## Prerequisites
- GitHub account with repository
- Netlify account (free tier available)
- Render account (free tier available)
- MongoDB Atlas account with active cluster
- Node.js installed locally (v14+)

---

## PART 1: BACKEND DEPLOYMENT (Render)

### Step 1.1: Prepare Backend Repository
1. Push your backend code to GitHub:
   ```bash
   cd backend
   git add .
   git commit -m "Backend ready for deployment"
   git push origin main
   ```

2. Ensure `package.json` has:
   ```json
   {
     "main": "server.js",
     "scripts": {
       "start": "node server.js",
       "dev": "nodemon server.js"
     }
   }
   ```

### Step 1.2: Setup Render.com
1. Go to [render.com](https://dashboard.render.com)
2. Click **New** → **Web Service**
3. Select your GitHub repository
4. Fill in the form:
   - **Name**: `fashion-ecommerce-backend` (or your preferred name)
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Region**: Choose closest to your location

### Step 1.3: Add Environment Variables in Render
Click **Environment** and add these variables:

```
PORT=5000
MONGO_URI=mongodb+srv://YOUR_USERNAME:YOUR_PASSWORD@YOUR_CLUSTER.mongodb.net/?appName=YOUR_APP_NAME
JWT_SECRET=your_strong_random_secret_key_here_change_this
JWT_EXPIRE=7d
CLIENT_URL=https://your-netlify-frontend.netlify.app
```

⚠️ **Critical**: Replace `CLIENT_URL` with your actual Netlify frontend URL (you'll get this after deploying frontend)

### Step 1.4: Deploy
- Click **Deploy**
- Wait for deployment to complete (5-10 minutes)
- Your backend URL will be: `https://fashion-ecommerce-backend.onrender.com`
- Save this URL for step 2

---

## PART 2: FRONTEND DEPLOYMENT (Netlify)

### Step 2.1: Prepare Frontend
1. Update `.env` file with your Render backend URL:
   ```
   VITE_API_URL=https://fashion-ecommerce-backend.onrender.com/api
   ```

2. Push to GitHub:
   ```bash
   cd FRONTEND
   git add .env
   git commit -m "Update API URL for production"
   git push origin main
   ```

### Step 2.2: Setup Netlify
1. Go to [netlify.com](https://netlify.com)
2. Click **Add new site** → **Import an existing project**
3. Select GitHub and choose your FRONTEND repository

### Step 2.3: Configure Build Settings
- **Base directory**: `FRONTEND` (if monorepo) or leave empty
- **Build command**: `npm run build`
- **Publish directory**: `dist`

### Step 2.4: Add Environment Variables
In **Site settings** → **Build & deploy** → **Environment**, add:
```
VITE_API_URL=https://fashion-ecommerce-backend.onrender.com/api
```

### Step 2.5: Deploy
- Click **Deploy site**
- Wait for deployment (3-5 minutes)
- Your frontend URL will be: `https://vogue-fashio.netlify.app` (or custom domain)

### Step 2.6: Update Backend CORS
1. Go back to Render dashboard
2. Go to your backend service settings
3. Update environment variable:
   ```
   CLIENT_URL=https://your-actual-netlify-frontend.netlify.app
   ```
4. Click **Deploy** to reapply changes

---

## PART 3: VERIFY INTEGRATION

### Test Backend API
1. Visit: `https://fashion-ecommerce-backend.onrender.com/api/health`
2. Should return: `{"success": true, "message": "Fashion E-Commerce API is running 🚀"}`

### Test Frontend
1. Visit your Netlify URL
2. Try these actions:
   - **Load Homepage** — Should load products from backend
   - **Login** — Try admin login (seed your admin user first)
   - **View Products** — Should fetch from backend API
   - **Add to Cart** — Should work locally
   - **Place Order** — Should submit to backend

### Monitor Logs
- **Render**: Go to service → **Logs** tab to see backend errors
- **Netlify**: Go to site → **Deploys** → **Deploy logs** for frontend issues

---

## PART 4: TROUBLESHOOTING

### Issue: Frontend shows "Cannot reach API"
**Cause**: CORS configuration issue  
**Fix**:
1. Check backend environment variable: `CLIENT_URL` must match your Netlify URL exactly (with https://)
2. Redeploy backend after updating
3. Clear browser cache: `Ctrl+Shift+Delete`

### Issue: Backend not starting on Render
**Solution**:
1. Check **Logs** tab for errors
2. Verify `MONGO_URI` is valid (test in MongoDB Atlas)
3. Ensure `PORT` is set to `5000` or empty
4. Check that all required packages are in `package.json`

### Issue: 401 Unauthorized errors
**Solution**:
1. Clear localStorage: Open DevTools → Application → Local Storage → Delete
2. Relogin at `/login`
3. Check JWT_SECRET is consistent between local and deployed versions

### Issue: Products not loading
**Solution**:
1. Verify products are seeded in MongoDB:
   ```bash
   node seedProducts.js
   ```
2. Check that `MONGO_URI` in backend can connect
3. In browser DevTools → Network tab, check API response

---

## PART 5: ENVIRONMENT CONFIGURATION REFERENCE

### Backend (`backend/.env`)
```
PORT=5000                              # Port number (Render assigns automatically)
MONGO_URI=mongodb+srv://...            # MongoDB Atlas connection string
JWT_SECRET=your_secret_key_here        # Should be long and random
JWT_EXPIRE=7d                          # Token expiration period
CLIENT_URL=https://netlify-domain      # Your frontend URL with https://
```

### Frontend (`FRONTEND/.env`)
```
VITE_API_URL=https://render-backend/api  # Your backend API URL with /api suffix
```

---

## PART 6: REDEPLOYMENT AFTER CODE CHANGES

### When you change backend code:
1. Push to GitHub main branch
2. Render automatically redeploys (no action needed)
3. Monitor in Render dashboard → Logs

### When you change frontend code:
1. Push to GitHub main branch
2. Netlify automatically redeploys (no action needed)
3. Monitor in Netlify dashboard → Deploys

### When you change environment variables:
**Backend (Render)**:
1. Go to Environment variables
2. Update the variable
3. Click "Save" 
4. Go back and click "Deploy" to apply

**Frontend (Netlify)**:
1. Go to Site settings → Environment
2. Update the variable
3. Click "Trigger deploy" to rebuild

---

## PART 7: MONITORING & MAINTENANCE

### Regular Checks
- [ ] Test login flow monthly
- [ ] Check Render logs for repeated errors
- [ ] Verify API health endpoint: `/api/health`
- [ ] Monitor MongoDB Atlas quota usage

### Cold Start Issue
- Render free tier may have 15-minute cold start delays
- Upgrade to Starter tier to prevent this
- Visit your API endpoint periodically to keep it warm

### Render Uptime
- Free tier without paid plans: ~99.9% uptime
- Paid tier required for guaranteed higher uptime

---

## Quick Validation Checklist

- [ ] Backend `.env` has correct PORT and CLIENT_URL
- [ ] Frontend `.env` has correct VITE_API_URL
- [ ] Both pushed to GitHub
- [ ] Render shows successful deployment (green status)
- [ ] Netlify shows successful deployment (green status)
- [ ] Backend /api/health endpoint responds
- [ ] Frontend loads at Netlify URL
- [ ] Frontend can login with valid credentials
- [ ] Products load on homepage
- [ ] Can add items to cart
- [ ] Can place orders

---

## Support Resources
- [Render Documentation](https://render.com/docs)
- [Netlify Documentation](https://docs.netlify.com)
- [MongoDB Atlas Help](https://www.mongodb.com/docs/atlas)
- [Express CORS Setup](https://expressjs.com/en/resources/middleware/cors.html)

