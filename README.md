# 💰 Expense Tracker - Full Stack Application

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Node](https://img.shields.io/badge/node-v22.19.0-green.svg)
![MongoDB](https://img.shields.io/badge/database-MongoDB-success.svg)
![Status](https://img.shields.io/badge/status-Production-brightgreen.svg)

**A modern, feature-rich expense tracking application with multi-user authentication, real-time analytics, and cloud deployment.**

[Live Demo](https://expensive-tracker-be.fly.dev/) | [Documentation](#documentation) | [Features](#features)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [API Documentation](#api-documentation)
- [Deployment](#deployment)
- [Screenshots](#screenshots)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## 🎯 Overview

**Expense Tracker** is a comprehensive full-stack web application designed to help users manage their personal finances efficiently. Built with modern web technologies, it provides a seamless experience for tracking expenses, setting budgets, and analyzing spending patterns.

### 🌟 What Makes This Project Special?

- **Multi-User System**: Secure JWT-based authentication supporting unlimited users
- **Real-time Analytics**: Interactive charts showing spending trends and category breakdowns
- **Cloud-Native**: Fully deployed on modern cloud infrastructure (Fly.io, MongoDB Atlas, Netlify)
- **Responsive Design**: Works flawlessly on desktop, tablet, and mobile devices
- **Dark Mode**: Eye-friendly interface with automatic theme persistence
- **Export Capabilities**: Generate professional PDF and Excel reports
- **Advanced Filtering**: Search and filter expenses by date, category, and amount

---

## ✨ Key Features

### 🔐 Authentication & Security
- User registration and login with email/password
- JWT-based authentication (30-day token expiry)
- Password encryption using bcrypt (10 salt rounds)
- Secure password reset via email token (10-minute expiry)
- Protected API routes with middleware

### 💵 Expense Management
- Add, edit, and delete expenses
- Categorize expenses (Food, Transport, Bills, Entertainment, etc.)
- Real-time expense tracking
- Monthly and yearly expense summaries
- User-specific data isolation

### 📊 Budget Planning
- Set monthly budget limits
- Visual budget progress indicators
- Budget vs. actual spending comparison
- Budget overage warnings
- Historical budget tracking

### 📈 Analytics & Reporting
- **Line Chart**: 6-month spending trend analysis
- **Pie Chart**: Category-wise expense distribution
- **Monthly Reports**: Detailed breakdown by category
- **Export to PDF**: Professional formatted reports with jsPDF
- **Export to Excel**: Spreadsheet format with SheetJS

### 🎨 User Interface
- **Dark/Light Mode**: Toggle with localStorage persistence
- **Responsive Design**: Mobile-first approach
- **Modern UI**: Glassmorphism effects and smooth animations
- **Toast Notifications**: Real-time feedback for user actions
- **Loading States**: Spinner indicators for async operations

### 🔍 Advanced Features
- **Search Functionality**: Find expenses by description
- **Date Range Filters**: Filter by custom date ranges
- **Category Filters**: Quick category-based filtering
- **Recurring Expenses**: Backend support for auto-recurring transactions
- **Email Notifications**: Infrastructure ready for budget alerts

---

## 🛠 Technology Stack

### Frontend
- **HTML5**: Semantic markup
- **CSS3**: Custom properties, Flexbox, Grid
- **Vanilla JavaScript (ES6+)**: No framework dependencies
- **Chart.js**: Data visualization library
- **jsPDF + AutoTable**: PDF generation
- **SheetJS (xlsx)**: Excel export functionality

### Backend
- **Node.js** (v22.19.0): Server runtime
- **Express.js** (v4.19.2): Web framework
- **MongoDB**: NoSQL database
- **Mongoose** (v8.16.4): ODM for MongoDB

### Authentication & Security
- **passport.js**: Authentication middleware
- **passport-jwt**: JWT strategy
- **jsonwebtoken**: Token generation
- **bcryptjs**: Password hashing
- **Joi**: Input validation

### DevOps & Deployment
- **Fly.io**: Backend hosting
- **MongoDB Atlas**: Database cloud hosting
- **Netlify**: Frontend hosting
- **Git/GitHub**: Version control

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Client (Browser)                      │
│  ┌─────────────┐  ┌──────────┐  ┌───────────────────┐  │
│  │  HTML/CSS   │  │ Chart.js │  │  Vanilla JS       │  │
│  └─────────────┘  └──────────┘  └───────────────────┘  │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTPS/REST API
                       ▼
┌─────────────────────────────────────────────────────────┐
│              Backend Server (Fly.io)                     │
│  ┌──────────────────────────────────────────────────┐  │
│  │              Express.js Application               │  │
│  │  ┌─────────┐  ┌────────────┐  ┌──────────────┐  │  │
│  │  │ Routes  │→ │Controllers │→ │  Middleware  │  │  │
│  │  └─────────┘  └────────────┘  └──────────────┘  │  │
│  └──────────────────────┬───────────────────────────┘  │
└─────────────────────────┼───────────────────────────────┘
                          │
                          ▼
           ┌──────────────────────────────┐
           │   MongoDB Atlas (Cloud DB)    │
           │  ┌────────┐  ┌─────────────┐ │
           │  │ Users  │  │  Expenses   │ │
           │  └────────┘  └─────────────┘ │
           │  ┌────────┐  ┌─────────────┐ │
           │  │Budgets │  │  Recurring  │ │
           │  └────────┘  └─────────────┘ │
           └──────────────────────────────┘
```

---

## 🚀 Installation

### Prerequisites
- Node.js (v22.x or higher)
- npm or yarn
- MongoDB account (Atlas or local)
- Git

### Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/thecodecouturier/Expensive-Tracker-BE.git
   cd Expensive-Tracker-BE
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create environment file**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables** (see [Environment Variables](#environment-variables))

5. **Start the server**
   ```bash
   npm start
   ```

6. **Access the application**
   ```
   http://localhost:3000
   ```

---

## 🔑 Environment Variables

Create a `.env` file in the root directory:

```env
# MongoDB Connection
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/expense-tracker

# Server Configuration
PORT=3000
NODE_ENV=development

# JWT Secret (Use a strong random string in production)
JWT_SECRET=your-super-secret-jwt-key-min-32-characters-long

# Email Configuration (Optional - for password reset)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
```

### Security Notes
- Never commit `.env` to version control
- Use strong, unique values for `JWT_SECRET` in production
- Rotate secrets regularly
- Use environment-specific configurations

---

## 📡 API Documentation

### Base URL
```
Production: https://expensive-tracker-be.fly.dev/api
Development: http://localhost:3000/api
```

### Authentication Endpoints

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securePassword123"
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "securePassword123"
}
```

#### Get Current User
```http
GET /api/auth/me
Authorization: Bearer <token>
```

#### Forgot Password
```http
POST /api/auth/forgot-password
Content-Type: application/json

{
  "email": "john@example.com"
}
```

#### Reset Password
```http
POST /api/auth/reset-password/:token
Content-Type: application/json

{
  "password": "newSecurePassword123"
}
```

### Expense Endpoints (Protected)

#### Get All Expenses
```http
GET /api/expenses
Authorization: Bearer <token>
```

#### Add Expense
```http
POST /api/expenses
Authorization: Bearer <token>
Content-Type: application/json

{
  "description": "Grocery Shopping",
  "amount": 150.50,
  "category": "Food",
  "date": "2025-11-15"
}
```

#### Update Expense
```http
PUT /api/expenses/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "description": "Updated description",
  "amount": 200.00
}
```

#### Delete Expense
```http
DELETE /api/expenses/:id
Authorization: Bearer <token>
```

#### Get Monthly Report
```http
GET /api/expenses/report/:year/:month
Authorization: Bearer <token>
```

### Budget Endpoints (Protected)

#### Get Budget
```http
GET /api/budgets?month=11&year=2025
Authorization: Bearer <token>
```

#### Set Budget
```http
POST /api/budgets
Authorization: Bearer <token>
Content-Type: application/json

{
  "limit": 5000,
  "month": 11,
  "year": 2025
}
```

---

## 🌐 Deployment

### Backend (Fly.io)

1. **Install Fly CLI**
   ```bash
   curl -L https://fly.io/install.sh | sh
   ```

2. **Login to Fly.io**
   ```bash
   fly auth login
   ```

3. **Deploy**
   ```bash
   fly deploy
   ```

4. **Set Secrets**
   ```bash
   fly secrets set MONGO_URI="your-mongodb-uri"
   fly secrets set JWT_SECRET="your-jwt-secret"
   fly secrets set NODE_ENV="production"
   ```

### Frontend (Netlify)

1. **Build frontend package**
   ```bash
   cd public
   zip -r ../frontend.zip .
   ```

2. **Deploy to Netlify**
   - Go to [Netlify Dashboard](https://app.netlify.com/)
   - Drag and drop `frontend.zip`
   - Or connect GitHub repository

### Database (MongoDB Atlas)

1. Create account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Add database user
4. Whitelist IP addresses (0.0.0.0/0 for all)
5. Get connection string
6. Add to environment variables

---

## 📸 Screenshots

### Dashboard - Light Mode
![Dashboard Light](docs/screenshots/dashboard-light.png)
*Main dashboard showing expense tracking and budget overview*

### Dashboard - Dark Mode
![Dashboard Dark](docs/screenshots/dashboard-dark.png)
*Dark mode for comfortable night-time usage*

### Analytics Charts
![Analytics](docs/screenshots/analytics.png)
*Interactive charts showing spending trends and category breakdown*

### Authentication
![Login](docs/screenshots/login.png)
*Secure login interface with modern design*

---

## 📁 Project Structure

```
expense-tracker/
├── controller/
│   ├── authController.js       # Authentication logic
│   └── expenseController.js    # Expense CRUD operations
├── middleware/
│   ├── auth.js                 # JWT verification middleware
│   └── logger.js               # Request logging
├── models/
│   ├── User.js                 # User schema
│   ├── Expense.js              # Expense schema
│   ├── Budget.js               # Budget schema
│   └── RecurringExpense.js     # Recurring expense schema
├── routes/
│   ├── authRoutes.js           # Auth endpoints
│   └── routes.js               # Expense/Budget endpoints
├── public/
│   ├── index.html              # Main dashboard
│   ├── login.html              # Login page
│   ├── register.html           # Registration page
│   ├── forgot-password.html    # Password reset request
│   ├── reset-password.html     # Password reset form
│   ├── script.js               # Main application logic
│   ├── auth.js                 # Authentication helpers
│   ├── config.js               # API configuration
│   ├── style.css               # Main styles
│   └── auth-style.css          # Auth pages styles
├── app.js                      # Express application
├── package.json                # Dependencies
├── .env                        # Environment variables (not in repo)
├── .gitignore                  # Git ignore rules
└── README.md                   # This file
```

---

## 🎓 Learning Outcomes

This project demonstrates proficiency in:

- ✅ **Full-stack Development**: Frontend + Backend + Database
- ✅ **RESTful API Design**: Industry-standard API architecture
- ✅ **Authentication & Authorization**: Secure user management
- ✅ **Database Design**: NoSQL schema modeling with Mongoose
- ✅ **Cloud Deployment**: Modern DevOps practices
- ✅ **Responsive Design**: Mobile-first approach
- ✅ **Data Visualization**: Interactive charts and reports
- ✅ **Security Best Practices**: Password hashing, JWT, input validation
- ✅ **Version Control**: Git workflow and collaboration
- ✅ **Problem Solving**: Real-world application development

---

## 🔄 Future Enhancements

- [ ] **Recurring Expenses**: Automatic expense creation
- [ ] **Email Notifications**: Budget alerts and summaries
- [ ] **Multi-currency Support**: Handle different currencies
- [ ] **Expense Categories Management**: Custom categories
- [ ] **Team/Family Accounts**: Shared expense tracking
- [ ] **Receipt Upload**: OCR for automatic data entry
- [ ] **Mobile App**: React Native or Flutter
- [ ] **AI Insights**: Spending predictions and recommendations
- [ ] **Integration with Banks**: Automatic transaction import
- [ ] **Tax Reporting**: Generate tax-ready reports

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style
- Use ES6+ features
- Follow existing code formatting
- Add comments for complex logic
- Write meaningful commit messages

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Contact

**Developer**: Adriano  
**Email**: your-email@example.com  
**GitHub**: [@thecodecouturier](https://github.com/thecodecouturier)  
**LinkedIn**: [Your LinkedIn Profile](https://linkedin.com/in/yourprofile)  

**Project Link**: [https://github.com/thecodecouturier/Expensive-Tracker-BE](https://github.com/thecodecouturier/Expensive-Tracker-BE)  
**Live Demo**: [https://expensive-tracker-be.fly.dev/](https://expensive-tracker-be.fly.dev/)

---

## 🙏 Acknowledgments

- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Chart.js Documentation](https://www.chartjs.org/)
- [Font Awesome Icons](https://fontawesome.com/)
- [Fly.io Platform](https://fly.io/)
- [Netlify Platform](https://www.netlify.com/)

---

<div align="center">

**Made with ❤️ for efficient personal finance management**

⭐ Star this repository if you found it helpful!

</div>
