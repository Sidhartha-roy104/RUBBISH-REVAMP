# RUBBISH-REVAMP 🗑️♻️

A comprehensive Waste Management System (WMS) designed to streamline waste collection requests and administrative management through an intuitive web-based platform.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Database Setup](#database-setup)
- [Configuration](#configuration)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Security Features](#security-features)
- [Contributing](#contributing)
- [License](#license)

## 🌟 Overview

RUBBISH-REVAMP is a modern waste management system that connects users with waste collection services. The platform features separate portals for administrators and users, enabling efficient waste collection request management and tracking.

## ✨ Features

### User Portal
- **User Registration & Authentication**
  - Secure signup with email verification
  - OTP-based email verification
  - Password recovery system
  - Session management
  
- **Waste Collection Requests**
  - Submit waste collection requests
  - Track request status
  - View collection history
  - Offline bin management

### Admin Portal
- **Admin Dashboard**
  - Manage user requests
  - View and process collection requests
  - User management
  - System analytics
  
- **Authentication**
  - Secure admin login
  - Separate admin registration
  - Role-based access control

### Security Features
- Password hashing
- Email verification via OTP
- Secure password reset functionality
- SQL injection prevention
- Session security

## 🛠️ Tech Stack

- **Frontend:**
  - HTML5
  - CSS3 (with custom wave animations)
  - JavaScript (vanilla)

- **Backend:**
  - PHP 7.4+
  - MySQL Database

- **Email Service:**
  - PHPMailer with Gmail SMTP

- **Assets:**
  - Custom CSS animations
  - Responsive design

## 📦 Installation

### Prerequisites

- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache/Nginx web server
- Composer (optional, for dependencies)
- Gmail account for SMTP (or other email service)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/Sidhartha-roy104/RUBBISH-REVAMP.git
   cd RUBBISH-REVAMP
   ```

2. **Set up your web server**
   - Place the project folder in your web server's document root (e.g., `htdocs` for XAMPP, `www` for WAMP)
   - Or configure a virtual host pointing to the project directory

3. **Configure PHP**
   - Ensure required PHP extensions are enabled:
     - `mysqli`
     - `pdo_mysql`
     - `openssl`
     - `mbstring`

## 💾 Database Setup

1. **Import the database**
   ```bash
   mysql -u your_username -p
   CREATE DATABASE wms;
   USE wms;
   SOURCE path/to/wms.sql;
   ```

2. **Or use phpMyAdmin**
   - Create a new database named `wms`
   - Import the `wms.sql` file

## ⚙️ Configuration

1. **Database Connection**
   
   Edit `connection.php` with your database credentials:
   ```php
   <?php
   $hostname = "localhost";
   $username = "your_username";
   $password = "your_password";
   $database = "wms";
   
   $conn = mysqli_connect($hostname, $username, $password, $database);
   
   if (!$conn) {
       die("Connection failed: " . mysqli_connect_error());
   }
   ?>
   ```

2. **Email Configuration**
   
   Configure your Gmail SMTP settings in the PHP files that use email functionality:
   - Enable "Less secure app access" in your Gmail account, OR
   - Use App Passwords (recommended) for Gmail 2FA accounts
   
   Update email credentials in the relevant PHP files (look for PHPMailer configuration).

3. **File Permissions**
   ```bash
   chmod 755 .
   chmod 644 *.php *.html *.css *.js
   ```

## 🚀 Usage

### For Users

1. **Access the application**
   - Navigate to `http://localhost/RUBBISH-REVAMP` (or your configured URL)
   - Click on the user portal/signup

2. **Registration**
   - Fill in the registration form
   - Verify email via OTP
   - Complete registration

3. **Login**
   - Use registered credentials to login
   - Access the user dashboard

4. **Submit Requests**
   - Navigate to "Submit Request" section
   - Fill in waste collection details
   - Track your request status

### For Admins

1. **Admin Access**
   - Navigate to admin login page
   - Use admin credentials to login

2. **Manage Requests**
   - View all user requests
   - Process and update request status
   - Manage user accounts

## 📁 Project Structure

```
RUBBISH-REVAMP/
├── .vscode/                    # VS Code configuration
├── adminlogin/                 # Admin login module
├── adminsignup/                # Admin signup module
├── assets/                     # Images, icons, and media files
├── phpGmailSMTP/              # Email functionality library
├── adminn.html                 # Admin dashboard page
├── adminnn.css                 # Admin dashboard styles
├── connection.php              # Database connection
├── controllerUserData.php      # User authentication controller
├── forgot-password.php         # Password recovery page
├── index.html                  # Landing page
├── login-user.php              # User login page
├── logout-user.php             # Logout functionality
├── navggg.css                  # Navigation styles
├── navigation.html             # Navigation component
├── new-password.php            # Password reset page
├── ofl bin.html               # Offline bin page
├── oflbin.html                # Offline bin alternative
├── password-changed.php        # Password change confirmation
├── reset-code.php              # OTP verification page
├── script.js                   # JavaScript utilities
├── signup-user.php             # User registration page
├── style.css                   # Main stylesheet
├── submitreq.css               # Submit request styles
├── submitreq.html              # Submit request page
├── subreq.css                  # Alternative request styles
├── user-otp.php                # OTP verification page
├── user.css                    # User dashboard styles
├── user.html                   # User dashboard page
├── wavestyle.css               # Wave animation styles
└── wms.sql                     # Database schema
```

## 🔒 Security Features

- **Password Security**
  - Passwords are hashed using secure algorithms
  - Password strength requirements
  - Secure password reset via email

- **Email Verification**
  - OTP-based email verification
  - Time-limited verification codes

- **Session Management**
  - Secure session handling
  - Auto-logout on inactivity
  - Session hijacking prevention

- **SQL Injection Prevention**
  - Prepared statements
  - Input validation and sanitization

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
   ```bash
   git checkout -b feature/YourFeatureName
   ```
3. Commit your changes
   ```bash
   git commit -m "Add some feature"
   ```
4. Push to the branch
   ```bash
   git push origin feature/YourFeatureName
   ```
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Sidhartha Roy**
- GitHub: [@Sidhartha-roy104](https://github.com/Sidhartha-roy104)

## 🐛 Known Issues

- Currently tracking issues through GitHub Issues

## 📮 Contact & Support

For support, email your concerns or open an issue on GitHub.

## 🔮 Future Enhancements

- Mobile application
- Real-time tracking of collection vehicles
- Payment integration
- Multi-language support
- Advanced analytics dashboard
- Notification system (SMS/Push)
- Route optimization for collectors

---

**Note:** Make sure to update the email configuration and database credentials before deploying to production. Never commit sensitive credentials to version control.

⭐ If you find this project useful, please consider giving it a star on GitHub!



