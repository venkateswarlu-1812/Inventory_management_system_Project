# 📦 Inventory Management System (IMS)

### A Modern Full-Stack Inventory & Order Management Platform

![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)
![Django](https://img.shields.io/badge/Django-Backend-092E20?logo=django)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)
![Supabase](https://img.shields.io/badge/Supabase-Database-3FCF8E?logo=supabase)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Styling-06B6D4?logo=tailwindcss)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Overview

The **Inventory Management System (IMS)** is a modern full-stack web application designed to streamline business operations through centralized product, inventory, customer, supplier, sales, and order management.

The platform provides dedicated interfaces for administrators and customers, enabling efficient stock monitoring, product management, order processing, sales analytics, and customer engagement.

Built using **Next.js, Django REST Framework, and PostgreSQL**, the application combines a responsive user interface with RESTful APIs and JWT-based authentication.

## 🎯 Project Objectives

- Simplify inventory and product management.
- Automate customer order processing and tracking.
- Provide centralized sales and revenue analytics.
- Enable efficient customer and user management.
- Implement secure authentication and protected routes.
- Deliver a responsive and user-friendly experience.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 👨‍💼 Admin Dashboard | Centralized business management |
| 👤 User Portal | Personalized customer experience |
| 📦 Product Management | Product and stock operations |
| 🛒 Cart & Orders | Shopping cart and order processing |
| 📊 Sales Analytics | Revenue and sales visualization |
| 👥 User Management | Customer information management |
| 📩 Contact Management | Customer queries and communication |
| 🔐 Authentication | JWT-based authentication |
| 🌙 Theme Support | Dark and light mode |

## 👨‍💼 Admin Features

### 📊 Dashboard & Analytics

- Sales performance visualization
- Revenue reports and analytics
- Inventory overview
- Customer statistics
- Order monitoring

### 📦 Product Management

- Add, edit, and delete products
- Manage product images and descriptions
- Update product pricing
- Monitor inventory and stock quantities

### 🛒 Order Management

- View customer orders
- Track order information
- Update order status
- Monitor order processing

### 👥 User Management

- View registered users
- Manage customer information
- View customer addresses

### 📩 Contact Management

- View customer messages
- Manage support requests
- Respond to customer queries

### 💰 Sales Management

- Track sales transactions
- Monitor revenue performance
- Visualize business statistics

## 👤 User Features

### 🏠 Home Page

- Featured products
- Product categories
- About the platform
- Contact information

### 🛍️ Product Browsing

- Browse available products
- View product details and images
- Access pricing information

### 🛒 Shopping Cart

- Add products to cart
- Remove products from cart
- Manage product quantities

### 📦 Order Management

- Place customer orders
- View order history
- Track order status

### 👤 Personal Dashboard

- Manage profile information
- Manage delivery addresses
- View recent activity
- Access order summaries

### 📩 Customer Support

- Submit contact messages
- Raise support requests

---

## 🏗️ System Architecture

The application follows a three-tier architecture that separates the presentation layer, business logic, and database management.

```text
┌───────────────────────────────────┐
│          Presentation Layer       │
│                                   │
│     Next.js 15 + React.js         │
│     Tailwind CSS + ShadCN UI      │
│     Admin & Customer Portals      │
└─────────────────┬─────────────────┘
                  │
                  │ REST API / JWT
                  ▼
┌───────────────────────────────────┐
│          Application Layer        │
│                                   │
│      Django REST Framework        │
│      Authentication & APIs        │
│      Business Logic               │
└─────────────────┬─────────────────┘
                  │
                  │ Django ORM
                  ▼
┌───────────────────────────────────┐
│             Data Layer            │
│                                   │
│      Supabase PostgreSQL          │
│      Users, Products, Orders      │
│      Sales & Contact Records      │
└───────────────────────────────────┘
```

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| Next.js 15 | Full-stack React framework |
| React.js | Component-based user interface |
| Tailwind CSS | Responsive styling |
| ShadCN UI | Reusable UI components |
| Framer Motion | Animations and transitions |
| Recharts | Analytics and data visualization |
| TanStack Table | Interactive data tables |
| React Query | Server-state management |
| Lucide Icons | Interface icons |

### Backend

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web application framework |
| Django REST Framework | RESTful API development |
| JWT | Token-based authentication |
| Django ORM | Database operations |
| Media Storage | Product image management |
| Firebase | Supporting cloud services |

### Database

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational database |
| Supabase | Cloud-hosted PostgreSQL platform |
| MySQL | Additional database technology |

---

## 📂 Project Structure

```text
IMS-Final-Project/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   │   ├── admin/
│   │   │   ├── user/
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   ├── about/
│   │   │   └── contact/
│   │   │
│   │   ├── components/
│   │   │   ├── admin/
│   │   │   ├── user/
│   │   │   ├── ui/
│   │   │   └── layouts/
│   │   │
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── store/
│   │   ├── utils/
│   │   └── lib/
│   │
│   ├── package.json
│   └── next.config.js
│
├── backend/
│   ├── inventory_backend/
│   ├── authentication/
│   ├── products/
│   ├── orders/
│   ├── users/
│   ├── sales/
│   ├── contacts/
│   ├── media/
│   ├── static/
│   ├── requirements.txt
│   └── manage.py
│
├── screenshots/
├── README.md
└── .gitignore
```

---

## 🔄 Application Workflow

```mermaid
flowchart TD
    A[User Registration / Login] --> B[User Home Page]
    B --> C[Browse Products]
    C --> D[Add Products to Cart]
    D --> E[Place Order]
    E --> F[Save Order to Database]
    F --> G[Admin Dashboard]
    G --> H[Manage Customer Orders]
    H --> I[Update Order Status]
    I --> J[Customer Order Tracking]
```

## 🔐 Authentication Workflow

```mermaid
flowchart TD
    A[Register / Login] --> B[Validate Credentials]
    B --> C{Valid Credentials?}
    C -->|No| D[Display Error]
    D --> A
    C -->|Yes| E[JWT Authentication]
    E --> F{User Role}
    F -->|Admin| G[Admin Dashboard]
    F -->|Customer| H[User Portal]
    G --> I[Protected Routes]
    H --> I
```

The authentication system uses JWT-based authentication and role-specific interfaces to control access to administrative and customer functionalities.

---

## 🚀 Getting Started

Follow the instructions below to configure and run the application locally.

### Prerequisites

Ensure the following software is installed:

- Node.js and npm
- Python and pip
- Git
- PostgreSQL or a configured Supabase database
- Visual Studio Code or another code editor

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/IMS-Final-project.git
cd IMS-Final-project
```

### 2️⃣ Frontend Setup

Navigate to the frontend directory:

```bash
cd frontend
```

Install the required dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the frontend application:

```text
http://localhost:3000
```

### 3️⃣ Backend Setup

Open a separate terminal and navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

Install backend dependencies:

```bash
pip install -r requirements.txt
```

Configure the database connection and required environment variables before applying migrations.

Apply database migrations:

```bash
python manage.py migrate
```

Create an administrator account if required:

```bash
python manage.py createsuperuser
```

Start the Django development server:

```bash
python manage.py runserver
```

Open the backend server:

```text
http://127.0.0.1:8000
```

### 4️⃣ Environment Configuration

Configure the required environment variables according to the project's frontend and backend settings.

Typical configuration includes:

- Django secret key
- Database connection credentials
- Frontend API base URL
- Allowed hosts and CORS origins
- Firebase configuration, where required

**Security Note:** Never commit database passwords, secret keys, access tokens, or private environment files to GitHub.

---

## 🌐 REST API Integration

The frontend communicates with the Django backend through RESTful APIs.

### Example API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products/` | Retrieve available products |
| POST | `/api/orders/` | Create a customer order |
| GET | `/api/users/` | Retrieve user information |
| POST | `/api/contact/` | Submit a contact message |

### Example API Request

```javascript
const response = await fetch(
  "http://127.0.0.1:8000/api/products/"
);

const products = await response.json();
console.log(products);
```

Protected endpoints require appropriate authentication credentials.

---

## 📸 Application Screenshots

### 🔐 Admin Login

Secure login interface for administrative access.

![Admin Login](screenshots/admin-login.png)

### 🏠 User Home Page

Responsive customer-facing interface for browsing products and accessing platform features.

![User Home](screenshots/user-home.png)

### 📊 Admin Dashboard

Centralized dashboard displaying inventory, customer, sales, and order information.

![Admin Dashboard](screenshots/admin-dashboard.png)

### 📈 Sales Analytics

Interactive charts and visualizations for monitoring sales and revenue performance.

![Sales Analytics](screenshots/admin-analytics.png)

### 👤 User Dashboard

Personalized customer dashboard for profile management, addresses, and order history.

![User Dashboard](screenshots/user-dashboard.png)

---

## 🔒 Security Features

- JWT-based user authentication
- Protected application routes
- Role-specific administrative and customer access
- Environment-based sensitive configuration
- Separation of frontend and backend responsibilities

## 🌟 Project Highlights

- Modern full-stack application architecture
- Dedicated administrator and customer interfaces
- Responsive and reusable UI components
- Interactive business analytics
- Centralized inventory and order management
- Dark and light theme support
- Cloud-hosted relational database
- RESTful frontend-backend communication

## 🚧 Challenges Faced

- Integrating the Next.js frontend with Django REST APIs.
- Implementing authentication and role-specific access.
- Maintaining consistency between product stock and customer orders.
- Managing database relationships across multiple application modules.
- Designing responsive dashboards with interactive charts and reusable components.

## 📈 Future Enhancements

- 📱 Dedicated mobile application
- 🔔 Real-time order and inventory notifications
- 📦 Intelligent inventory forecasting
- 🤖 AI-powered business analytics
- 📊 Advanced reporting and export functionality
- 💳 Online payment gateway integration
- 📷 Barcode and QR code scanning
- 🏬 Multi-warehouse inventory management
- ⚠️ Automated low-stock alerts
- 📄 Automated invoice generation

---

## 🤝 Contributing

Contributions are welcome to improve the functionality, performance, and usability of the application.

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/new-feature
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push the branch.

```bash
git push origin feature/new-feature
```

5. Create a pull request.

---

## 📝 Conclusion

The Inventory Management System demonstrates the practical implementation of modern full-stack web development technologies to address business inventory and order management requirements. By integrating Next.js, Django REST Framework, and PostgreSQL, the application provides a centralized platform for managing products, customers, sales, and orders. Interactive dashboards and dedicated user interfaces improve accessibility and operational efficiency. The modular architecture provides a foundation for future enhancements, including intelligent inventory forecasting, real-time notifications, and advanced business analytics.

---

## 📄 License

This project is licensed under the **MIT License**.

See the `LICENSE` file for more information.

## 👨‍💻 Development Team

**Venkateswarlu Vennampalli**  
**Hitesh Kumar S**  
**Ganesh Ramba**  
**Harinandan**

🎓 **Amrita Vishwa Vidyapeetham**

📧 **Contact:** [venkateswarlu4466@gmail.com](mailto:venkateswarlu4466@gmail.com)

🔗 **GitHub:** [Venkateswarlu1813](https://github.com/Venkateswarlu1813/)

---

## ⭐ Support the Project

If you find this project useful, consider giving the repository a star and sharing it with others.

**Made with ❤️ using Next.js + Django + PostgreSQL**

**Inventory Management System — Simplifying Inventory, Empowering Businesses.**
