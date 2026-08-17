# Hospital Management System (MediCare)

A comprehensive full-stack Hospital Management System built with Node.js, Express, and MongoDB. This application provides a complete solution for managing hospital operations including patient management, doctor scheduling, appointments, beds, laboratory tests, pharmacy operations, and billing.

## 📋 Table of Contents

- Features
- Tech Stack
- Prerequisites
- Installation
- Configuration
- Usage
- Project Structure
- API Endpoints
- Database Schema
- Testing
- Contributing
- License

## ✨ Features

- **User Authentication**: Secure JWT-based authentication with OTP verification
- **Patient Management**: Register, update, and manage patient records
- **Doctor Management**: Manage doctor profiles and specializations
- **Appointment Scheduling**: Book and manage doctor appointments
- **Bed Management**: Track and manage hospital bed availability
- **Laboratory Services**: Manage lab tests and results
- **Pharmacy Management**: Handle medication inventory and prescriptions
- **Billing System**: Generate and manage patient billing records
- **Email Notifications**: OTP and email notifications via Nodemailer
- **Real-time Dashboard**: Interactive statistics and data visualization
- **User Roles**: Different access levels for admin, doctors, and patients

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js 5.2.1
- **Databases**: 
  - MongoDB (Primary) with Mongoose 9.4.1
  - SQLite3 with Sequelize 6.37.8
- **Authentication**: JWT (jsonwebtoken 9.0.3), bcryptjs
- **Email Service**: Nodemailer 8.0.5
- **CORS**: Enabled for cross-origin requests

### Frontend
- **HTML5**: Responsive frontend interface
- **JavaScript**: Asynchronous API communication

## 📦 Prerequisites

Before you begin, ensure you have:

- Node.js (v14 or higher)
- npm or yarn package manager
- MongoDB (local or cloud instance)
- Git

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Hospital-Management-System
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Create environment file**
   ```bash
   cp .env.example .env
   ```

4. **Update `.env` file with your configuration** (see Configuration section)

5. **Seed the database** (optional)
   ```bash
   npm run seed
   ```
   Or use the batch file:
   ```bash
   run-seed.bat
   ```

## ⚙️ Configuration

Create a `.env` file in the root directory with the following variables:

```env
# Server Configuration
PORT=3000
NODE_ENV=development

# Database Configuration
MONGO_URI=mongodb://127.0.0.1:27017/medicare
DB_HOST=localhost
DB_USER=root
DB_PASS=password
DB_NAME=hospital_management

# JWT Configuration
JWT_SECRET=your_super_secret_key_here_change_in_production

# Email Configuration
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:3000
```

## 📖 Usage

### Start the Server

```bash
npm start
```

Or use the batch file:

```bash
start.bat
```

The server will start on `http://localhost:3000`

### Access the Application

1. Open your browser
2. Navigate to `http://localhost:3000`
3. Register or login with your credentials
4. Enter the OTP sent to your email
5. Access the hospital management dashboard

## 📁 Project Structure

```
Hospital-Management-System/
├── models/
│   └── index.js              # Database schemas (Mongoose & Sequelize)
├── scratch/
│   ├── test_login.js         # Login tests
│   ├── test_register.js      # Registration tests
│   ├── test_user_reg.js      # User registration tests
│   └── verify_auth.js        # Authentication verification
├── assets/                   # Static assets (images, styles, etc.)
├── server.js                 # Express server configuration
├── seed.js                   # Database seeding script
├── index.html                # Frontend interface
├── test_auth.js              # Authentication tests
├── test_billing.js           # Billing system tests
├── test_otp_auth.js          # OTP authentication tests
├── test_pharmacy.js          # Pharmacy module tests
├── package.json              # NPM dependencies
├── .env                      # Environment variables (not in repo)
├── .gitignore               # Git ignore file
└── README.md                # This file
```

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/verify-otp` - Verify OTP
- `POST /api/auth/logout` - User logout

### Patients
- `GET /api/patients` - Get all patients
- `GET /api/patients/:id` - Get patient by ID
- `POST /api/patients` - Create new patient
- `PUT /api/patients/:id` - Update patient
- `DELETE /api/patients/:id` - Delete patient

### Doctors
- `GET /api/doctors` - Get all doctors
- `GET /api/doctors/:id` - Get doctor by ID
- `POST /api/doctors` - Add new doctor
- `PUT /api/doctors/:id` - Update doctor
- `DELETE /api/doctors/:id` - Delete doctor

### Appointments
- `GET /api/appointments` - Get all appointments
- `POST /api/appointments` - Book appointment
- `PUT /api/appointments/:id` - Update appointment
- `DELETE /api/appointments/:id` - Cancel appointment

### Additional Modules
- `/api/beds` - Bed management
- `/api/labs` - Laboratory services
- `/api/pharmacy` - Pharmacy operations
- `/api/billing` - Billing records
- `/api/stats` - Dashboard statistics

## 🗄️ Database Schema

### Collections/Tables
- **Users**: User accounts with authentication info
- **Patients**: Patient demographics and medical records
- **Doctors**: Doctor profiles and specializations
- **Appointments**: Appointment bookings and scheduling
- **Beds**: Hospital bed inventory and status
- **Labs**: Laboratory tests and results
- **Pharmacy**: Medication inventory and prescriptions
- **Billing**: Patient billing and payment records
- **Stats**: Dashboard statistics and metrics

## 🧪 Testing

The project includes various test files for validation:

```bash
# Run authentication tests
node test_auth.js

# Run OTP authentication tests
node test_otp_auth.js

# Run billing system tests
node test_billing.js

# Run pharmacy tests
node test_pharmacy.js

# Test login validation
node scratch/test_login_validation.js
```

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License - see the LICENSE file for details.

## 📧 Support

For issues, questions, or suggestions, please:
- Open an issue on GitHub
- Contact the development team
- Check the `walkthrough.md` for additional integration details

## 🎯 Future Enhancements

- [ ] Patient admission/discharge workflows
- [ ] Advanced reporting and analytics
- [ ] Mobile app integration
- [ ] Real-time notifications
- [ ] Payment gateway integration
- [ ] Medical records digitization
- [ ] Telemedicine features
- [ ] Inventory management improvements

---

**Made with ❤️ for Hospital Management**
