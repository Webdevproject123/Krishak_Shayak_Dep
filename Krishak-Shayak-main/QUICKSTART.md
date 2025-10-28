# Quick Start Guide - Krishak Shayak

This guide will help you quickly set up and run the Krishak Shayak application locally.

---

## ⚡ Prerequisites

- Node.js v18+ installed
- MongoDB running (local or Atlas)
- Git installed
- Code editor (VS Code recommended)

---

## 🚀 Quick Setup (5 Minutes)

### Step 1: Clone & Install

```bash
# Clone repository
git clone https://github.com/yourusername/krishak-shayak.git
cd krishak-shayak

# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
```

### Step 2: Configure Environment Variables

#### Backend (.env)

```bash
cd server
cp .env.example .env
```

Edit `server/.env`:

```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/krishak-shayak
JWT_SECRET=mysupersecretkey12345
FRONTEND_URL=http://localhost:5173
```

#### Frontend (.env)

```bash
cd client
cp .env.example .env
```

Edit `client/.env`:

```env
VITE_API_URL=http://localhost:5000/api
VITE_RAZORPAY_KEY_ID=rzp_test_your_key
VITE_RAZORPAY_KEY_SECRET=your_secret
VITE_SCHEMES_SHEET_URL=https://docs.google.com/spreadsheets/d/e/your-sheet-id/pub?output=csv
```

### Step 3: Start MongoDB

**Option A: Local MongoDB**

```bash
# Windows
net start MongoDB

# macOS/Linux
sudo systemctl start mongodb
```

**Option B: MongoDB Atlas**

- Use Atlas connection string in MONGODB_URI

### Step 4: Run Application

**Terminal 1 - Backend**

```bash
cd server
npm start
```

✅ Server running at http://localhost:5000

**Terminal 2 - Frontend**

```bash
cd client
npm run dev
```

✅ Frontend running at http://localhost:5173

---

## 🎯 Test the Application

1. **Open browser**: http://localhost:5173
2. **Register**: Create a new user account
3. **Login**: Sign in with credentials
4. **Test Features**:
   - Browse marketplace
   - Check weather forecasts
   - View market prices
   - Explore government schemes

---

## 🔧 Common Issues

### Backend won't start

```bash
# Check if MongoDB is running
mongosh

# Check if port 5000 is available
netstat -ano | findstr :5000  # Windows
lsof -i :5000                  # Mac/Linux
```

### Frontend won't start

```bash
# Clear npm cache
npm cache clean --force

# Remove node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### CORS errors

- Verify FRONTEND_URL in server/.env matches frontend URL
- Restart backend server after changing .env

---

## 📝 Default Test Accounts

No default accounts - register a new user to get started!

---

## 🎉 You're Ready!

Your Krishak Shayak application is now running locally.

**Next Steps:**

- Explore the application features
- Read [DEPLOYMENT.md](./DEPLOYMENT.md) for production deployment
- Check [README.md](./README.md) for detailed documentation

---

## 📞 Need Help?

- Check logs in terminal for errors
- Review .env configuration
- Ensure MongoDB is running
- Verify all dependencies are installed

**Happy Coding! 🌾**
