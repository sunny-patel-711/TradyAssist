# TradyAssist - Tradespeople & Supplier Management Platform
> **Note:** This is a private company project. This repository contains only this README to demonstrate my work and contributions to the project. The full source code is proprietary and cannot be shared publicly.
## 📖 About the Project
**TradyAssist** is a comprehensive web platform designed to streamline operations for **Tradespeople ("Tradies")** and **Suppliers**. The platform facilitates seamless interaction between these two key groups, allowing Tradies to manage jobs, request quotes, and handle invoicing, while enabling Suppliers to manage their catalogues and orders.
The application also features a robust **Admin Panel** for managing users, subscriptions, and platform-wide settings.
## 👨‍💻 My Contribution
I was the **Lead Backend Developer** for this project, responsible for the entire server-side logic, database architecture, and dynamic functionality. While the static HTML/CSS templates were created by a frontend developer, I integrated them into a fully functional dynamic application.
**Key Responsibilities:**
*   **Backend Architecture:** Designed and built the complete backend using **Laravel 10**.
*   **Dynamic Integration:** Converted static HTML templates into dynamic Blade views.
*   **Real-Time Chat:** Developed a separate **Node.js & Socket.io** microservice to handle real-time messaging between Tradies and Suppliers.
*   **Database Management:** Designed the complex MySQL database schema to handle users, roles, jobs, invoices, and product data.
*   **API Development:** Built RESTful APIs for mobile app consumption and internal AJAX requests.
*   **Payment Integration:** Implemented **Stripe** for handling subscription plans and payments.
*   **Role-Based Access Control (RBAC):** Implemented secure permission systems for Admins, Tradies, and Suppliers using Spatie.
## 🚀 Key Features
### 🛠️ For Tradies & Suppliers
*   **User Authentication:** Secure Login/Signup with Email OTP verification.
*   **Job Management:** Create, track, and manage jobs.
*   **Quotation System:** Request, generate, and approve/reject quotations effectively.
*   **Invoicing:** Generate PDF invoices, send them via email, and track payments.
*   **Real-Time Chat:** Instant messaging between users for quick coordination.
*   **Subscription Plans:** Tiered subscription access managed via Stripe.
### ⚙️ Admin Dashboard
*   **User Management:** Manage Tradies, Suppliers, and internal Admin staff.
*   **Content Management:** Manage dynamic content like Cities, Suburbs, Industries, and Tags.
*   **Financial Reports:** View earnings, user trends, and subscription statuses.
*   **Notification System:** Send platform-wide notifications or targeted emails.
## 💻 Technology Stack
**Backend:**
*   **PHP 8.1 / Laravel 10** (Core Framework)
*   **MySQL** (Database)
*   **Node.js / Express** (Chat Server)
*   **Socket.io** (Real-time Websockets)
*   **Redis** (Caching & Queues)
**Key Libraries & Tools:**
*   **Stripe SDK** (Payments)
*   **Spatie Permissions** (RBAC)
*   **JWT Auth** (API Authentication)
*   **DataTables** (Server-side Table rendering)
*   **DomPDF / Excel** (Reporting)
**Frontend (Integration):**
*   **Bootstrap 5**
*   **jQuery / AJAX**
*   **Vite** (Asset Bundling)
---
*Developed with passion and precision. For more details on my work, please feel free to contact me.*