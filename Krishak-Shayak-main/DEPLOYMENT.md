# Krishak Shayak - Deployment Guide

Complete guide to deploy the Krishak Shayak application with **Backend on Render** and **Frontend on Vercel**.

---

## 📋 Prerequisites

Before deploying, ensure you have:

- GitHub account
- Render account (https://render.com)
- Vercel account (https://vercel.com)
- MongoDB Atlas account (https://www.mongodb.com/cloud/atlas)
- Razorpay account (https://razorpay.com)
- Google Sheets with published CSV (for Government Schemes)

---

## 🗄️ Part 1: MongoDB Atlas Setup

### 1. Create MongoDB Cluster

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Sign in or create an account
3. Create a new cluster (Free tier is sufficient)
4. Wait for the cluster to be created (5-10 minutes)

### 2. Configure Database Access

1. Go to **Database Access** → **Add New Database User**
2. Create a username and strong password
3. Set **Database User Privileges** to "Read and write to any database"
4. Click **Add User**

### 3. Configure Network Access

1. Go to **Network Access** → **Add IP Address**
2. Click **Allow Access from Anywhere** (0.0.0.0/0)
3. Click **Confirm**

### 4. Get Connection String

1. Click **Connect** on your cluster
2. Choose **Connect your application**
3. Copy the connection string
4. Replace `<password>` with your database user password
5. Replace `<dbname>` with `krishak-shayak`
6. Final format: `mongodb+srv://username:password@cluster.mongodb.net/krishak-shayak`

---

## 🚀 Part 2: Backend Deployment on Render

### 1. Push Code to GitHub

```bash
# If not already a git repository
cd server
git init
git add .
git commit -m "Prepare for deployment"

# Create a new repository on GitHub and push
git remote add origin https://github.com/yourusername/krishak-shayak-backend.git
git branch -M main
git push -u origin main
```

### 2. Create Web Service on Render

1. Go to [Render Dashboard](https://dashboard.render.com)
2. Click **New** → **Web Service**
3. Connect your GitHub repository
4. Select the repository: `krishak-shayak-backend`

### 3. Configure Build Settings

- **Name**: `krishak-shayak-api` (or any name)
- **Region**: Choose closest to your users
- **Branch**: `main`
- **Root Directory**: `server` (if monorepo) or leave blank
- **Runtime**: `Node`
- **Build Command**: `npm install`
- **Start Command**: `node index.js`
- **Instance Type**: `Free`

### 4. Add Environment Variables

Click **Advanced** → **Add Environment Variable** and add:

```
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/krishak-shayak
JWT_SECRET=your_super_secret_jwt_key_here_minimum_32_characters
FRONTEND_URL=https://your-app.vercel.app
```

**Important Notes:**

- Replace `MONGODB_URI` with your actual MongoDB Atlas connection string
- Generate a strong `JWT_SECRET` (use a password generator)
- `FRONTEND_URL` will be updated after Vercel deployment

### 5. Deploy

1. Click **Create Web Service**
2. Wait for deployment to complete (5-10 minutes)
3. Copy your backend URL: `https://krishak-shayak-api.onrender.com`

### 6. Test Backend

- Open: `https://krishak-shayak-api.onrender.com`
- You should see: "Krishak Shayak API is running"

---

## 🌐 Part 3: Frontend Deployment on Vercel

### 1. Push Frontend to GitHub

```bash
cd client
git init
git add .
git commit -m "Prepare frontend for deployment"

# Create a new repository on GitHub and push
git remote add origin https://github.com/yourusername/krishak-shayak-frontend.git
git branch -M main
git push -u origin main
```

### 2. Import Project to Vercel

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Click **Add New** → **Project**
3. Import your GitHub repository: `krishak-shayak-frontend`
4. Select the repository

### 3. Configure Project Settings

- **Framework Preset**: Vite
- **Root Directory**: `client` (if monorepo) or `./`
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Install Command**: `npm install`

### 4. Add Environment Variables

Click **Environment Variables** and add:

```
VITE_API_URL=https://krishak-shayak-api.onrender.com/api
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
VITE_RAZORPAY_KEY_SECRET=your_razorpay_key_secret
VITE_SCHEMES_SHEET_URL=your_google_sheets_csv_url
```

**Important Notes:**

- Replace `VITE_API_URL` with your Render backend URL
- Get Razorpay keys from https://dashboard.razorpay.com/app/keys
- Use your published Google Sheets CSV URL

### 5. Deploy

1. Click **Deploy**
2. Wait for deployment (2-5 minutes)
3. Copy your frontend URL: `https://your-app.vercel.app`

---

## 🔄 Part 4: Update Backend with Frontend URL

### 1. Update Render Environment Variable

1. Go to Render Dashboard → Your Web Service
2. Go to **Environment** tab
3. Update `FRONTEND_URL` to: `https://your-app.vercel.app`
4. Click **Save Changes**
5. Render will automatically redeploy

---

## ✅ Part 5: Verification & Testing

### 1. Test Backend API

```bash
curl https://krishak-shayak-api.onrender.com/
# Should return: "Krishak Shayak API is running"
```

### 2. Test Frontend

1. Open your Vercel URL: `https://your-app.vercel.app`
2. Test user registration and login
3. Try adding products to marketplace
4. Test weather, market prices, and government schemes
5. Test payment integration (use Razorpay test cards)

### 3. Check CORS

- Ensure frontend can communicate with backend
- Check browser console for CORS errors
- If issues, verify `FRONTEND_URL` in Render

---

## 🔧 Part 6: Environment Variables Reference

### Backend (Render)

```env
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/krishak-shayak
JWT_SECRET=your_jwt_secret_minimum_32_characters
FRONTEND_URL=https://your-app.vercel.app
```

### Frontend (Vercel)

```env
VITE_API_URL=https://krishak-shayak-api.onrender.com/api
VITE_RAZORPAY_KEY_ID=rzp_live_xxxxxxxxx
VITE_RAZORPAY_KEY_SECRET=your_razorpay_secret
VITE_SCHEMES_SHEET_URL=https://docs.google.com/spreadsheets/d/e/xxx/pub?output=csv
```

---

## 🔐 Security Checklist

- [ ] Use production Razorpay keys (not test keys)
- [ ] Generate strong JWT secret (minimum 32 characters)
- [ ] MongoDB Atlas: Secure username and password
- [ ] Enable MongoDB Atlas IP whitelist (or allow all for Render)
- [ ] Keep `.env` files out of Git (in `.gitignore`)
- [ ] Use HTTPS for all API calls
- [ ] Set `NODE_ENV=production` on Render

---

## 🚨 Common Issues & Solutions

### Issue 1: CORS Error

**Problem**: Frontend can't connect to backend

**Solution**:

1. Verify `FRONTEND_URL` in Render matches your Vercel URL exactly
2. Ensure CORS middleware is properly configured in `server/index.js`
3. Redeploy backend after updating `FRONTEND_URL`

### Issue 2: MongoDB Connection Failed

**Problem**: Backend can't connect to MongoDB

**Solution**:

1. Check MongoDB connection string format
2. Verify username and password are correct
3. Ensure IP whitelist allows Render's IPs (use 0.0.0.0/0)
4. Check MongoDB Atlas cluster is running

### Issue 3: Environment Variables Not Working

**Problem**: API calls fail or undefined errors

**Solution**:

1. Vercel: Ensure all variables start with `VITE_`
2. Redeploy after adding/updating environment variables
3. Check variable names have no typos
4. Clear browser cache and reload

### Issue 4: Render Free Tier Sleep

**Problem**: First request takes 30-60 seconds

**Solution**:

- Render free tier sleeps after inactivity
- First request wakes up the service (cold start)
- Consider upgrading to paid tier for 24/7 availability
- Use a service like UptimeRobot to ping every 14 minutes

### Issue 5: Build Fails on Vercel

**Problem**: Deployment fails during build

**Solution**:

1. Check build logs for specific errors
2. Ensure all dependencies are in `package.json`
3. Verify Node version compatibility
4. Test build locally: `npm run build`

---

## 📊 Monitoring & Maintenance

### Monitor Backend (Render)

- Check Render dashboard for logs
- Monitor API response times
- Watch for errors in logs
- Set up email alerts for downtime

### Monitor Frontend (Vercel)

- Check Vercel analytics for traffic
- Monitor build logs for errors
- Use Vercel's real-time logs
- Set up custom domain (optional)

### Database Maintenance (MongoDB Atlas)

- Monitor storage usage (Free tier: 512MB)
- Check connection metrics
- Set up backup schedule
- Review slow queries

---

## 🔄 Updating Deployed Application

### Update Backend

```bash
# Make changes to server code
git add .
git commit -m "Update backend"
git push origin main
# Render auto-deploys on push
```

### Update Frontend

```bash
# Make changes to client code
git add .
git commit -m "Update frontend"
git push origin main
# Vercel auto-deploys on push
```

### Update Environment Variables

- **Render**: Dashboard → Environment → Save Changes (auto-redeploys)
- **Vercel**: Dashboard → Settings → Environment Variables → Save (redeploy)

---

## 📱 Custom Domain Setup (Optional)

### For Vercel (Frontend)

1. Go to Project Settings → Domains
2. Add your custom domain
3. Update DNS records as instructed
4. Wait for DNS propagation (5 minutes - 48 hours)

### For Render (Backend)

1. Go to Settings → Custom Domain
2. Add your custom domain
3. Update DNS records (CNAME or A record)
4. Update `VITE_API_URL` in Vercel to use new domain

---

## 🎉 Deployment Complete!

Your Krishak Shayak application is now live!

- **Frontend**: https://your-app.vercel.app
- **Backend**: https://krishak-shayak-api.onrender.com
- **Database**: MongoDB Atlas

### Share Your App

- Share frontend URL with users
- Test all features in production
- Monitor logs for any issues
- Gather user feedback

---

## 📞 Support

If you encounter issues:

1. Check the **Common Issues** section above
2. Review Render and Vercel logs
3. Check MongoDB Atlas metrics
4. Verify all environment variables are correct

---

## 🔗 Useful Links

- [Render Documentation](https://render.com/docs)
- [Vercel Documentation](https://vercel.com/docs)
- [MongoDB Atlas Documentation](https://docs.atlas.mongodb.com/)
- [Razorpay Documentation](https://razorpay.com/docs/)

---

**Last Updated**: October 28, 2025
**Version**: 1.0
