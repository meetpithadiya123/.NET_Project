<div align="center">

# 🛒 UrbanCart — E-Commerce Web Application

**A full-stack e-commerce platform built with ASP.NET Core 10 MVC, Entity Framework Core, and Microsoft SQL Server (Monstar/online database deployment).**

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET_Core-MVC-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://docs.microsoft.com/aspnet/core/)
[![Entity Framework Core](https://img.shields.io/badge/EF_Core-10.0-512BD4?style=for-the-badge&logo=dotnet)](https://docs.microsoft.com/ef/core/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-Monstar_Online_DB-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

</div>

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Database Schema](#-database-schema)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Configuration](#-configuration)
- [Database Setup](#-database-setup)
- [Email Service](#-email-service)
- [Security](#-security)
- [Screenshots](#-screenshots)
- [Deployment](#-deployment)
- [License](#-license)

---

## 🧾 About the Project

**UrbanCart** is a fully functional, production-ready e-commerce web application developed in **ASP.NET Core 10 MVC**. It features a complete customer-facing shopping experience alongside a powerful admin dashboard. The database is deployed online using **Monstar (online MS SQL Server hosting)**.

> Built as a semester project demonstrating real-world full-stack .NET development with professional-grade architecture, security hardening, and email notification integration.

---

## ✨ Features

### 🛍️ Customer Panel
| Feature | Description |
|---|---|
| 🔐 Registration & Login | Secure session-based authentication with duplicate email prevention |
| 🏠 Homepage | Product showcase with live search and category filtering |
| 🔍 Search & Autocomplete | Real-time JSON-powered search suggestions API |
| 📦 Product Catalogue | Browse all products with related products by category |
| 🛒 Shopping Cart | Add to cart (AJAX), update quantity, remove items |
| 💳 Checkout | Full checkout flow with shipping details and payment method selection |
| ✅ Order Confirmation | Transaction receipt page with unique TXN ID |
| 📧 Email Receipt | Automated HTML order confirmation email (Brevo API / SMTP) |
| 📜 Order History | View all past orders with item breakdown |
| 👤 Profile Management | Update personal info, address, phone, city |
| 💬 Feedback | Submit feedback / contact form |
| ℹ️ About Page | Store information page |

### 🛠️ Admin Panel
| Feature | Description |
|---|---|
| 🔐 Admin Login / Logout | Session-protected dashboard access |
| 📊 Dashboard | KPI cards — total products, customers, orders, revenue, feedback count |
| 👥 Customer Management | View, update, delete customers; view customer details |
| 🗂️ Category CRUD | Add, edit, delete product categories (FK constraint protection) |
| 📦 Product CRUD | Add, update, delete products with image upload (GUID-based naming) |
| 🛒 Cart Management | View all carts, update cart status, delete cart items |
| 💬 Feedback Management | View and delete submitted customer feedback |
| 💳 Payments & Orders | Full order management with search, filter by payment mode/status, revenue KPIs |
| 🧾 Payment Receipt | Detailed per-order receipt view with all order items |
| ✏️ Update Order Status | Change order status (Placed → Processing → Shipped → Completed) |
| 👤 Admin Profile | Update admin name, email, password |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | ASP.NET Core 10 MVC |
| **Language** | C# 13 |
| **ORM** | Entity Framework Core 10 |
| **Database** | Microsoft SQL Server — hosted on **Monstar (Online DB)** |
| **Frontend** | Razor Views (.cshtml), Bootstrap 5, jQuery, jQuery Validation |
| **Email** | Brevo (Sendinblue) SMTP/HTTPS API + fallback Gmail SMTP |
| **Compression** | Brotli + Gzip response compression |
| **Rate Limiting** | ASP.NET Core built-in `RateLimiter` (120 req/min per IP) |
| **Image Storage** | Local `wwwroot/product_images/` with GUID file naming |
| **Session** | ASP.NET Core distributed session (90-min idle timeout) |

---

## 🗄️ Database Schema

The application uses **9 database tables** managed via EF Core Code-First Migrations:

```
tbl_admin          → Admin accounts
tbl_customer       → Registered customers
tbl_category       → Product categories
tbl_product        → Products (linked to category via FK)
tbl_cart           → Shopping cart items (status: 0=active, 1=purchased)
tbl_feedback       → Customer feedback submissions
tbl_faqs           → FAQ entries
tbl_order          → Orders (linked to customer, with payment details)
tbl_order_item     → Individual order line items (linked to order & product)
```

**Key Relationships:**
- `Product` → `Category` (Many-to-One)
- `Order` → `Customer` (Many-to-One, Cascade Delete)
- `OrderItem` → `Order` (Many-to-One, Cascade Delete)
- `OrderItem` → `Product` (Many-to-One, Restrict Delete)

---

## 📁 Project Structure

```
E-Commerce-Website/
├── Controllers/
│   ├── AdminController.cs        # Full admin CRUD + payments + dashboard
│   └── CustomerController.cs     # Shopping, cart, checkout, orders, email
├── Models/
│   ├── Admin.cs
│   ├── Customer.cs
│   ├── Category.cs
│   ├── Product.cs
│   ├── Cart.cs
│   ├── Order.cs
│   ├── OrderItem.cs
│   ├── Feedback.cs
│   ├── Faqs.cs
│   ├── Mycontext.cs              # EF Core DbContext
│   ├── AdminDashboardViewModel.cs
│   └── CheckoutViewModel.cs
├── Services/
│   ├── IEmailService.cs          # Email service interface
│   └── EmailService.cs           # Brevo API + SMTP fallback implementation
├── Views/
│   ├── Admin/                    # 14 admin views (dashboard, CRUD, payments...)
│   ├── Customer/                 # 12 customer views (home, cart, checkout...)
│   └── Shared/                   # Layout + partial views
├── Migrations/                   # EF Core migration history
├── wwwroot/
│   ├── product_images/           # Uploaded product images (GUID-named)
│   ├── website/                  # Custom CSS, JS, SVG banners
│   └── lib/                      # Bootstrap 5, jQuery, jQuery Validation
├── appsettings.json              # Connection string + email config
├── Program.cs                    # App startup, middleware, DI registration
└── Dockerfile                    # Container deployment support
```

---

## 🚀 Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Visual Studio 2022+](https://visualstudio.microsoft.com/) or VS Code
- Access to your **Monstar online SQL Server** database (connection string required)

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/E-Commerce-Website.git
cd E-Commerce-Website
```

### Restore & Build

```bash
dotnet restore
dotnet build
```

---

## ⚙️ Configuration

Open `appsettings.json` and update with your **Monstar online database** connection string and email settings:

```json
{
  "ConnectionStrings": {
    "myconnection": "Server=YOUR_MONSTAR_SERVER;Database=ecommerce_website;User Id=YOUR_USER;Password=YOUR_PASSWORD;TrustServerCertificate=True;"
  },
  "EmailSettings": {
    "Provider": "Brevo",
    "ApiKey": "YOUR_BREVO_API_KEY",
    "SenderEmail": "your_sender@email.com",
    "SenderName": "UrbanCart Store"
  }
}
```

> ⚠️ **Never commit real credentials to GitHub.** Use environment variables or [.NET User Secrets](https://docs.microsoft.com/aspnet/core/security/app-secrets) for local development.

---

## 🗃️ Database Setup

This project uses **EF Core Code-First Migrations** with **Monstar online SQL Server** as the deployment database.

### Apply Migrations

```bash
dotnet ef database update
```

This will create all 9 tables automatically on your Monstar online SQL Server database.

### Migration History

| Migration | Description |
|---|---|
| `adminMigration` | Admin table |
| `customerMigration` | Customer table |
| `categoryMigration` | Category table |
| `productMigration` | Product table |
| `cartMigration` | Cart table |
| `feedbackMigration` | Feedback table |
| `faqsMigration` | FAQs table |
| `update-product-and-category-migration` | Product/Category updates |
| `AddOrderAndOrderItem` | Orders & OrderItems tables |

---

## 📧 Email Service

UrbanCart sends **automated HTML order confirmation emails** after successful payment.

### How it works:
1. **Primary**: Brevo (Sendinblue) HTTPS API — used when `EmailSettings:ApiKey` is configured *(recommended for cloud/Render deployment, port 443, never blocked)*
2. **Fallback**: Direct SMTP via Gmail — used locally when no API key is set

### Email Features:
- 🎨 Fully styled HTML email template with UrbanCart branding
- 📋 Order details table (product name, qty, unit price, subtotal)
- 💰 Total amount with FREE shipping highlight
- 📍 Delivery address & estimated 3–5 business day notice
- 🔒 Sent asynchronously in background (non-blocking redirect)

---

## 🔒 Security

UrbanCart implements multiple layers of security hardening:

| Security Feature | Implementation |
|---|---|
| **CSRF Protection** | `[ValidateAntiForgeryToken]` on all POST endpoints |
| **Session Security** | HttpOnly, SameSite=Lax, SecurePolicy cookies |
| **Rate Limiting** | 120 requests/minute per IP (brute force & DoS protection) |
| **Security Headers** | `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, `Referrer-Policy`, `Permissions-Policy` |
| **Response Compression** | Brotli + Gzip (fastest level, HTTPS enabled) |
| **Image Validation** | Whitelist of allowed extensions + 10MB file size limit |
| **GUID File Naming** | Prevents file path guessing/enumeration for uploaded images |
| **Static File Caching** | 30-day Cache-Control headers for optimal performance |
| **Server Header Removal** | `Server` and `X-Powered-By` headers stripped from responses |
| **DB Transaction Safety** | `BeginTransactionAsync()` with rollback on payment failure |

---

## 📸 Screenshots

> *(Add your screenshots here)*

| Page | Preview |
|---|---|
| 🏠 Home / Product Listing | `screenshot-home.png` |
| 🛒 Shopping Cart | `screenshot-cart.png` |
| 💳 Checkout | `screenshot-checkout.png` |
| ✅ Order Success | `screenshot-order-success.png` |
| 📊 Admin Dashboard | `screenshot-admin-dashboard.png` |
| 💳 Admin Payments | `screenshot-admin-payments.png` |

---

## 🌐 Deployment

### Database
- **Monstar Online SQL Server** — connect via the provided connection string in `appsettings.json` (or environment variable `ConnectionStrings__myconnection`)

### Application (Docker)
A `Dockerfile` is included for containerized deployment:

```bash
docker build -t urbancart .
docker run -p 8080:8080 \
  -e ConnectionStrings__myconnection="YOUR_MONSTAR_CONNECTION_STRING" \
  -e EmailSettings__ApiKey="YOUR_BREVO_API_KEY" \
  urbancart
```

### Recommended Platforms
- **Render** (free tier) with Monstar online DB
- **Azure App Service**
- **Railway**

---

**Email Address  - admin@gmail.com <br>**
***Password - admin123**
## 📄 License

This project is for educational purposes as part of a Semester 5 .NET course project.

---

<div align="center">

**Made with ❤️ using ASP.NET Core 10 MVC**

⭐ Star this repo if you found it useful!

</div>
