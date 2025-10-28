# Krishak Shayak - Agricultural Marketplace Platform

![Krishak Shayak Logo](https://via.placeholder.com/800x200/4ade80/ffffff?text=Krishak+Shayak)

## 🌾 About

**Krishak Shayak** (Farmer's Helper) is a comprehensive digital platform designed to empower Indian farmers by connecting them directly with buyers and providing essential agricultural information and tools to boost productivity and profitability.

---

## ✨ Key Features

### 🛒 Marketplace

- **Direct Selling**: Farmers can list and sell products without middlemen
- **Shop Management**: Create and manage digital shops with products
- **Order Processing**: Complete order management system for buyers and sellers
- **Secure Payments**: Integrated Razorpay payment gateway (UPI, Cards, COD)

### 💰 Market Price Intelligence

- **Live Commodity Prices**: Real-time market prices from Government of India API
- **State & City Filters**: Filter prices by location using smart search
- **Price Comparison**: Compare prices across different markets
- **Pagination**: Easy navigation through 1000+ commodity records

### 🌦️ Weather Forecasts

- **3-Hour Intervals**: Detailed weather forecasts every 3 hours
- **OpenWeatherMap Integration**: Accurate weather data
- **Temperature & Conditions**: Temperature, humidity, precipitation data
- **Location-based**: City-specific weather information

### 🏛️ Government Schemes

- **Comprehensive Database**: 60+ government schemes for farmers
- **Dynamic Updates**: Google Sheets integration for real-time updates
- **Search & Filter**: Find schemes by name, department, or description
- **Detailed Information**: Eligibility, benefits, and official links

### 👤 User Management

- **User Authentication**: Secure JWT-based authentication
- **Seller Dashboard**: Manage shops, products, and orders
- **Order Tracking**: Track item-level order status
- **Profile Management**: Update user information and preferences

---

## 🛠️ Tech Stack

### Frontend

- **React 19.1.0** - Modern UI framework
- **Vite** - Fast build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **React Router DOM** - Client-side routing
- **Axios** - HTTP client for API calls
- **Papaparse** - CSV parsing for Google Sheets
- **Razorpay SDK** - Payment integration

### Backend

- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Token authentication
- **bcryptjs** - Password hashing
- **CORS** - Cross-origin resource sharing

### External APIs & Services

- **Data.gov.in API** - Government market price data
- **OpenWeatherMap API** - Weather forecasts
- **CountriesNow API** - India states and cities data
- **Razorpay** - Payment gateway
- **Google Sheets** - Dynamic government schemes data
- **MongoDB Atlas** - Cloud database hosting

---

## 📁 Project Structure

```
Krishak-Shayak/
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── components/    # Reusable components
│   │   ├── pages/         # Page components
│   │   ├── services/      # API service files
│   │   └── assets/        # Images and static files
│   ├── .env               # Environment variables
│   ├── .env.example       # Environment template
│   ├── vercel.json        # Vercel configuration
│   └── package.json       # Frontend dependencies
│
├── server/                 # Backend Node.js application
│   ├── controllers/       # Request handlers
│   ├── models/            # Database models
│   ├── routes/            # API routes
│   ├── middleware/        # Custom middleware
│   ├── .env               # Environment variables
│   ├── .env.example       # Environment template
│   └── package.json       # Backend dependencies
│
├── DEPLOYMENT.md          # Deployment guide
└── README.md              # This file
```

---

## 🚀 Local Development Setup

### Prerequisites

- Node.js (v18 or higher)
- MongoDB (local or Atlas)
- npm or yarn package manager

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/krishak-shayak.git
cd krishak-shayak
```

### 2. Setup Backend

```bash
cd server

# Install dependencies
npm install

# Create .env file (copy from .env.example)
cp .env.example .env

# Update .env with your credentials:
# - MONGODB_URI: Your MongoDB connection string
# - JWT_SECRET: Generate a secure secret key
# - FRONTEND_URL: http://localhost:5173

# Start server
npm start
# Server runs on http://localhost:5000
```

### 3. Setup Frontend

```bash
cd client

# Install dependencies
npm install

# Create .env file (copy from .env.example)
cp .env.example .env

# Update .env with your credentials:
# - VITE_API_URL: http://localhost:5000/api
# - VITE_RAZORPAY_KEY_ID: Your Razorpay key
# - VITE_RAZORPAY_KEY_SECRET: Your Razorpay secret
# - VITE_SCHEMES_SHEET_URL: Your Google Sheets CSV URL

# Start development server
npm run dev
# Frontend runs on http://localhost:5173
```

### 4. Access Application

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:5000
- **API Test**: http://localhost:5000/ (should show "Krishak Shayak API is running")

---

## 🌐 Deployment

For detailed deployment instructions, see **[DEPLOYMENT.md](./DEPLOYMENT.md)**

### Quick Links

- **Backend**: Deploy on [Render](https://render.com)
- **Frontend**: Deploy on [Vercel](https://vercel.com)
- **Database**: Use [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)

---

## 🔑 Environment Variables

### Backend (.env)

```env
NODE_ENV=production
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/krishak-shayak
JWT_SECRET=your_jwt_secret_key_here
FRONTEND_URL=https://your-app.vercel.app
```

### Frontend (.env)

```env
VITE_API_URL=https://your-backend.onrender.com/api
VITE_RAZORPAY_KEY_ID=your_razorpay_key_id
VITE_RAZORPAY_KEY_SECRET=your_razorpay_secret
VITE_SCHEMES_SHEET_URL=your_google_sheets_csv_url
```

---

## 📚 API Documentation

### Authentication

- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login

### Users

- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update user profile

### Products

- `GET /api/products` - Get all products
- `POST /api/products` - Create new product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

### Orders

- `GET /api/orders` - Get user orders
- `POST /api/orders` - Create new order
- `PATCH /api/orders/:orderId/items/:itemId` - Update order item status

### Seller

- `GET /api/seller/shop` - Get seller shop
- `POST /api/seller/shop` - Create seller shop
- `GET /api/seller/orders` - Get seller orders

---

## 🎨 Features in Detail

### Marketplace

- Browse products by category
- Shop-based product organization
- Product search and filtering
- Shopping cart management
- Secure checkout process
- Multiple payment methods (UPI, Cards, COD)

### Market Price

- Government-verified commodity prices
- Real-time data from Data.gov.in
- State and city-wise filtering
- Pagination for large datasets
- Download and export options

### Weather

- 3-hour interval forecasts
- 5-day weather predictions
- Temperature, humidity, precipitation
- Weather condition icons
- City-based search

### Government Schemes

- 60+ farmer welfare schemes
- Search by name or description
- Filter by government department
- Complete eligibility criteria
- Direct links to official websites
- Auto-updates via Google Sheets

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Authors

- **Lavish Shakya** - _Initial work_

---

## 🙏 Acknowledgments

- Government of India for Market Price API
- OpenWeatherMap for Weather API
- Razorpay for Payment Gateway
- MongoDB Atlas for Database Hosting
- Render for Backend Hosting
- Vercel for Frontend Hosting

---

## 📞 Support

For support, email lavishshakya066@gmail.com or open an issue in the repository.

---

## 🔗 Links

- **Live Demo**: [Coming Soon]
- **Documentation**: [DEPLOYMENT.md](./DEPLOYMENT.md)
- **API Docs**: [Coming Soon]

---

**Made with ❤️ for Indian Farmers**

```bash
git clone https://github.com/lavishshakya/Krishak-Shayak.git
cd Krishak-Shayak
```
