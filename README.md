# 🏢 Rental Management System - Frontend Only

A modern, responsive frontend-only Rental Management System built with React. This application provides role-based dashboards for Admins, Property Owners, and Tenants with comprehensive property, tenant, and payment management features.

## ✨ Features

### 🔐 Authentication
- **Login Page**: Secure login with email and password
- **Registration Page**: Role-based registration (Admin, Property Owner, Tenant)
- **Forgot Password**: Link to password recovery (UI only)
- Clean and modern authentication UI

### 👨‍💼 Admin Dashboard
- View all registered properties
- Approve newly registered properties
- Update or delete property information
- View property subscription payment history
- View comprehensive reports and statistics
- Dashboard with key metrics and pending approvals

### 🏠 Property Owner Dashboard
- Approve or reject tenant registrations under their properties
- View list of tenants under their properties
- Delete tenants
- View transaction reports
- View comprehensive reports and statistics
- Dashboard with property and tenant metrics

### 👤 Tenant Dashboard
- Select a property during registration
- View monthly payment history (table and timeline views)
- Update personal information
- Display payment status and overdue payments
- Dashboard with payment statistics
- View property details

### 🎨 UI/UX Features
- Clean, modern, and mobile-responsive layout
- FontAwesome icons throughout the interface
- Role-based navigation bars
- Cards, tables, forms, and modals
- Smooth animations and transitions
- Professional color scheme

## 🚀 Quick Start

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```

3. **Open your browser:**
   Navigate to `http://localhost:5173` (or the port shown in the terminal)

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

## 📋 Project Structure

```
rental-management-system/
├── index.html              # Main HTML file
├── package.json            # Dependencies and scripts
├── vite.config.js          # Vite configuration
├── src/
│   ├── main.jsx           # React entry point
│   ├── App.jsx            # Main app component with routing
│   ├── index.css          # Global styles
│   ├── pages/
│   │   ├── Login.jsx      # Login page
│   │   ├── Login.css      # Login styles
│   │   ├── Register.jsx   # Registration page
│   │   ├── Register.css   # Registration styles
│   │   ├── AdminDashboard.jsx    # Admin dashboard
│   │   ├── OwnerDashboard.jsx    # Property owner dashboard
│   │   ├── TenantDashboard.jsx   # Tenant dashboard
│   │   └── Dashboard.css  # Dashboard styles
│   └── services/
│       ├── authService.js # Authentication service
│       └── dataService.js # Data management service
└── README.md              # This file
```

## 🎯 Usage Guide

### Registration

1. Click **"Register Now"** on the login page
2. **Select your role**:
   - **Admin**: Requires admin code (use "ADMIN2024" for demo)
   - **Property Owner**: Requires company name
   - **Tenant**: Must select an approved property
3. Fill in all required information
4. Submit the registration form

### Login

1. Enter your registered email and password
2. Click **"Sign In"**
3. You'll be redirected to your role-specific dashboard

### Admin Features

- **Properties Tab**: View all properties, approve pending properties, edit/delete properties
- **Reports Tab**: View comprehensive statistics and reports
- **Payment History**: Click "Payments" button on any property to view payment history

### Property Owner Features

- **Dashboard**: View property and tenant statistics, approve pending tenant registrations
- **Tenants Tab**: View all tenants, approve/reject pending tenants, delete tenants
- **Reports Tab**: View property and revenue reports
- **Transactions Tab**: View all payment transactions

### Tenant Features

- **Dashboard**: View property details, payment statistics, and next payment due
- **Payments Tab**: View payment history in table and timeline format
- **Profile Tab**: Update personal information (name, email, phone)

## 💾 Data Storage

All data is stored in the browser's **localStorage**. This means:

- ✅ Data persists between sessions
- ✅ No backend server required
- ⚠️ Data is browser-specific
- ⚠️ Clearing browser data will delete all information
- ⚠️ Data is not shared between browsers/devices

## 📝 Sample Data

The application comes with sample data:
- 3 sample properties (2 approved, 1 pending)
- Sample payment records
- You can register users and they will be stored in localStorage

## 🔧 Demo Accounts

**Pre-configured accounts** are automatically created when you first access the application:

- **Admin**: 
  - Email: `admin@demo.com`
  - Password: `admin123`
  
- **Property Owner**: 
  - Email: `owner@demo.com`
  - Password: `owner123`
  
- **Tenant**: 
  - Email: `tenant@demo.com`
  - Password: `tenant123`

> 📄 See `DEMO_CREDENTIALS.md` for detailed information about these accounts.

You can also register new accounts by clicking "Register Now" on the login page.

## 🎨 Technologies Used

- **React 18**: Modern React with hooks
- **React Router 6**: Client-side routing
- **Vite**: Fast build tool and dev server
- **FontAwesome**: Icon library
- **CSS3**: Modern styling with CSS variables
- **localStorage**: Client-side data persistence

## 📱 Responsive Design

The application is fully responsive and works on:
- **Desktop**: Full-featured layout
- **Tablet**: Adaptive grid layouts
- **Mobile**: Touch-friendly interface with stacked navigation

## 🔐 Security Notes

⚠️ **Important**: This is a frontend-only application for demonstration purposes.

- Passwords are stored in plain text (for demo only)
- No real authentication or authorization
- No backend validation
- Not suitable for production use without a proper backend

## 🚀 Future Enhancements

Potential features that could be added:
- Backend API integration
- Real authentication and authorization
- Password hashing
- Email notifications
- PDF report generation
- Data export (CSV, Excel)
- Charts and graphs for analytics
- Search and filter enhancements
- File uploads for documents
- Multi-language support

## 📄 License

MIT

## 🤝 Contributing

This is a frontend-only demonstration application. Feel free to customize and extend it for your needs!

## 📞 Support

For issues or questions, please check the code comments or create an issue in the repository.

---

**Enjoy managing your rental properties! 🏠**
