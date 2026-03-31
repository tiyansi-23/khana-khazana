# Khana Khazana 🍽️

A PHP-based food ordering and restaurant management system with admin panel, user authentication, cart functionality, and payment integration.

## Features

- **User Features**
  - User registration and login
  - Browse food menu by categories
  - Add to cart functionality
  - Online payment integration
  - Order tracking with invoice generation
  - Contact and review system
  - Location-based services

- **Admin Features**
  - Dashboard for managing orders
  - Food menu management
  - User management
  - Order tracking and status updates
  - Payment monitoring

## Tech Stack

- **Backend**: PHP (Core PHP, no framework)
- **Database**: MySQL
- **Frontend**: HTML, CSS, JavaScript
- **PDF Generation**: FPDF library
- **Payment**: Integrated payment gateway

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/khana-khazana.git
   cd khana-khazana
   ```

2. **Setup Database**
   - Create a MySQL database named `foodmenu`
   - Import the SQL file from `SQL/` directory

3. **Configure Environment Variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` file with your database credentials:
   ```
   DB_HOST=localhost
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   DB_NAME=foodmenu
   ```

4. **Place in Web Server**
   - Move the project to your web server directory (e.g., `htdocs` for XAMPP, `www` for WAMP)
   - Access via `http://localhost/khana_khazana`

5. **Admin Access**
   - Default admin credentials can be found in the database

## Project Structure

```
khana_khazana/
├── Admin/           # Admin panel files
├── config/          # Configuration files
├── css/             # Stylesheets
├── fonts/           # Font files for PDF
├── fpd/             # FPDF library for invoices
├── img/             # Image uploads
├── SQL/             # Database schema
├── *.php            # Main application files
└── .env.example     # Environment template
```

## Key Files

| File | Description |
|------|-------------|
| `index.php` | Homepage with food menu slider |
| `userlogin.php` | User authentication |
| `register_user.php` | User registration |
| `food_menu.php` | Food menu display |
| `add_to_cart.php` | Shopping cart functionality |
| `Payment.php` | Payment processing |
| `invoice.php` | Order invoice generation |
| `Admin/` | Admin dashboard directory |

## Security Notes

- Change default admin credentials immediately after installation
- Keep `.env` file private (added to `.gitignore`)
- Regularly update database passwords
- Use HTTPS in production

## Requirements

- PHP 7.0 or higher
- MySQL 5.6 or higher
- Apache/Nginx web server
- FPDF library (included)
