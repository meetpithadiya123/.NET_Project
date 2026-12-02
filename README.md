<div align="center">

<img src="E-Commerce-Website/urbancart-banner.svg" alt="UrbanCart 3D banner" width="100%" />

<a href="https://github.com/"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=900&color=A78BFA&center=true&vCenter=true&width=760&lines=Full-stack+e-commerce+on+ASP.NET+Core+10+MVC;Customer+store+%2B+powerful+admin+dashboard;Secure+checkout+%E2%80%A2+Email+receipts+%E2%80%A2+Rate+limiting;Cloud-hosted+SQL+Server+with+EF+Core" alt="Typing animation" /></a>

<br />

**A full-stack e-commerce platform built with ASP.NET Core 10 MVC, Entity Framework Core, and Microsoft SQL Server (Monstar ASP .NET online database).**

<br />

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET_Core-MVC-7C3AED?style=for-the-badge&logo=dotnet&logoColor=white)](https://docs.microsoft.com/aspnet/core/)
[![EF Core](https://img.shields.io/badge/EF_Core-10.0-EC4899?style=for-the-badge&logo=dotnet&logoColor=white)](https://docs.microsoft.com/ef/core/)
[![SQL Server](https://img.shields.io/badge/SQL_Server-Monstar_Online_DB-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](#-deployment)

<br />

<a href="#-getting-started"><img src="https://img.shields.io/badge/🚀_GET_STARTED-7C3AED?style=for-the-badge&labelColor=2E1065" alt="Get Started" /></a>
<a href="#-features"><img src="https://img.shields.io/badge/✨_FEATURES-EC4899?style=for-the-badge&labelColor=500724" alt="Features" /></a>
<a href="#%EF%B8%8F-database-schema"><img src="https://img.shields.io/badge/🗄️_DATABASE-0EA5E9?style=for-the-badge&labelColor=082F49" alt="Database" /></a>
<a href="#-security"><img src="https://img.shields.io/badge/🔒_SECURITY-10B981?style=for-the-badge&labelColor=064E3B" alt="Security" /></a>
<a href="#-deployment"><img src="https://img.shields.io/badge/🌐_DEPLOY-F59E0B?style=for-the-badge&labelColor=451A03" alt="Deploy" /></a>

<br /><br />

<table>
  <tr>
    <td align="center" width="150"><h2>2</h2><sub><b>Panels<br/>Customer + Admin</b></sub></td>
    <td align="center" width="150"><h2>9</h2><sub><b>Database<br/>Tables</b></sub></td>
    <td align="center" width="150"><h2>26</h2><sub><b>Razor<br/>Views</b></sub></td>
    <td align="center" width="150"><h2>120</h2><sub><b>Req/min<br/>Rate Limit</b></sub></td>
    <td align="center" width="150"><h2>90</h2><sub><b>Min Session<br/>Timeout</b></sub></td>
  </tr>
</table>

</div>

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Shopping Flow](#-shopping-flow)
- [Features](#-features)
- [Tech Stack](#%EF%B8%8F-tech-stack)
- [Database Schema](#%EF%B8%8F-database-schema)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Configuration](#%EF%B8%8F-configuration)
- [Database Setup](#%EF%B8%8F-database-setup)
- [Email Service](#-email-service)
- [Security](#-security)
- [Screenshots](#-screenshots)
- [Deployment](#-deployment)
- [Demo Admin Access](#-demo-admin-access)
- [License](#-license)

---

## 🧾 About the Project

**UrbanCart** is a fully functional e-commerce web application developed in **ASP.NET Core 10 MVC**. It features a complete customer-facing shopping experience alongside a powerful admin dashboard. The database is deployed online using **Monstar (online MS SQL Server hosting)**.

> Built as a semester project demonstrating real-world full-stack .NET development with professional-grade architecture, security hardening, and email notification integration.

### 🔄 Shopping Flow

```mermaid
flowchart LR
    A["🏠 Browse<br/>search & filter"] --> B["🛒 Add to Cart<br/>AJAX"]
    B --> C["💳 Checkout<br/>shipping + payment"]
    C --> D["✅ Order Confirmed<br/>unique TXN ID"]
    D --> E["📧 Email Receipt<br/>Brevo / SMTP"]
    D --> F["🛠️ Admin updates status<br/>Placed → Shipped → Completed"]

    style A fill:#7C3AED,stroke:#5B21B6,color:#fff
    style B fill:#A855F7,stroke:#7E22CE,color:#fff
    style C fill:#EC4899,stroke:#BE185D,color:#fff
    style D fill:#10B981,stroke:#047857,color:#fff
    style E fill:#0EA5E9,stroke:#0369A1,color:#fff
    style F fill:#F59E0B,stroke:#B45309,color:#fff
```

---

## ✨ Features

<div align="center">
  <img src="https://img.shields.io/badge/🛍️_CUSTOMER_PANEL-SHOP_•_PAY_•_TRACK-7C3AED?style=for-the-badge&labelColor=2E1065" alt="Customer Panel" />
</div>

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

<br />

<div align="center">
  <img src="https://img.shields.io/badge/🛠️_ADMIN_PANEL-MANAGE_•_ANALYZE_•_CONTROL-EC4899?style=for-the-badge&labelColor=500724" alt="Admin Panel" />
</div>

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

<details>
<summary><strong>📐 View Relationship Diagram</strong></summary>

<br />

```mermaid
erDiagram
    CATEGORY ||--o{ PRODUCT : groups
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--o{ CART : owns
    PRODUCT ||--o{ CART : "added to"
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "sold as"

    CATEGORY {
        int Id PK
        string Name
    }
    PRODUCT {
        int Id PK
        int CategoryId FK
        string Name
        decimal Price
    }
    CUSTOMER {
        int Id PK
        string Name
        string Email
    }
    CART {
        int Id PK
        int CustomerId FK
        int ProductId FK
        int Status
    }
    ORDER {
        int Id PK
        int CustomerId FK
        decimal Total
        string Status
    }
    ORDER_ITEM {
        int Id PK
        int OrderId FK
        int ProductId FK
        int Quantity
    }
```

</details>

---

## 📁 Project Structure

<details>
<summary><strong>Click to view full directory tree</strong></summary>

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
├── assets/
│   └── urbancart-banner.svg      # README 3D banner
├── appsettings.json              # Connection string + email config
├── Program.cs                    # App startup, middleware, DI registration
└── Dockerfile                    # Container deployment support
```

</details>

---

## 🚀 Getting Started

> [!TIP]
> **Quick Summary:** Install .NET 10 SDK ➔ set your connection string ➔ `dotnet ef database update` ➔ `dotnet run`.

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

> [!WARNING]
> **Never commit real credentials to GitHub.** Use environment variables or [.NET User Secrets](https://docs.microsoft.com/aspnet/core/security/app-secrets) for local development.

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

### How it works
1. **Primary**: Brevo (Sendinblue) HTTPS API — used when `EmailSettings:ApiKey` is configured *(recommended for cloud/Render deployment, port 443, never blocked)*
2. **Fallback**: Direct SMTP via Gmail — used locally when no API key is set

### Email Features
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

> *(Add your screenshots to `docs/screenshots/` and replace the placeholders below)*

| 🏠 Home / Product Listing | 🛒 Shopping Cart |
|:---:|:---:|
| `screenshot-home.png` | `screenshot-cart.png` |

| 💳 Checkout | ✅ Order Success |
|:---:|:---:|
| `screenshot-checkout.png` | `screenshot-order-success.png` |

| 📊 Admin Dashboard | 💳 Admin Payments |
|:---:|:---:|
| `screenshot-admin-dashboard.png` | `screenshot-admin-payments.png` |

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

## 🔑 Demo Admin Access

| Field | Value |
|:---|:---|
| **Email** | `admin@gmail.com` |
| **Password** | `admin123` |

> [!CAUTION]
> These are demo credentials for evaluation only. Change them before exposing the app publicly.

---

## 📄 License

This project is for educational purposes as part of a Semester 5 .NET course project.

---

<div align="center">

**Made with ❤️ using ASP.NET Core 10 MVC**

⭐ Star this repo if you found it useful!

<br />

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:F59E0B,50:EC4899,100:7C3AED&section=footer" alt="footer wave" width="100%" />

</div>
