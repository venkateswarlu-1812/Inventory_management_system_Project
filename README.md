Inventory Management System (IMS)


    

📖 Overview
Inventory Management System (IMS) is a modern full-stack web application designed to help businesses efficiently manage products, inventory, customers, suppliers, sales, and orders through a centralized platform.

The application provides:

👨‍💼 Admin Dashboard
👤 User Portal
📦 Product Management
🛒 Cart & Orders
📊 Sales Analytics
👥 User Management
📩 Contact Management
🔐 Authentication System
🌙 Dark/Light Theme Support
✨ Features
👨‍💼 Admin Features
Dashboard
📈 Sales Analytics
📊 Revenue Reports
📦 Inventory Overview
👥 Customer Statistics
🛒 Order Monitoring
Product Management
Add Products
Edit Products
Delete Products
Product Images
Stock Management
Order Management
Track Orders
Update Status
View Customer Orders
User Management
View Users
Manage User Information
View Addresses
Contact Management
View Contact Messages
Respond to User Queries
Sales Management
Sales Tracking
Revenue Analytics
👤 User Features
Home Page
Featured Products
Product Categories
About IMS
Contact Information
Products
Browse Products
Product Details
Product Images
Pricing Information
Cart
Add to Cart
Remove from Cart
Quantity Management
Orders
Place Orders
View Order History
Track Orders
Dashboard
Profile Information
Address Management
Recent Activity
Order Overview
Contact Us
Send Messages
Support Requests
🏗️ System Architecture
┌─────────────────────────┐
│      Next.js Frontend   │
└────────────┬────────────┘
             │ REST API
             ▼
┌─────────────────────────┐
│ Django REST Framework   │
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│ Supabase PostgreSQL DB  │
└─────────────────────────┘
🛠️ Tech Stack
Frontend
⚛️ Next.js 15
🎨 Tailwind CSS
🧩 ShadCN UI
🎬 Framer Motion
📊 Recharts
📋 TanStack Table
🔄 React Query
🎯 Lucide Icons
⚛️ React.js
Backend
🐍 Django
🚀 Django REST Framework
🔐 JWT Authentication
📁 Media Storage
🔥 Firebase
Database
🐬 MySQL
🐘 PostgreSQL
⚡ Supabase
📂 Project Structure
IMS-Final-Project/
│
├── frontend/
│   │
│   ├── public/
│   ├── src/
│   │   │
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
│   │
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
│
├── README.md
│
└── .gitignore
🔄 Application Flow
User
 │
 ▼
Home Page
 │
 ▼
Browse Products
 │
 ▼
Add to Cart
 │
 ▼
Place Order
 │
 ▼
Order Saved
 │
 ▼
Admin Dashboard
 │
 ▼
Manage Orders
🔐 Authentication Flow
Register
   │
   ▼
Login
   │
   ▼
JWT Authentication
   │
   ▼
Protected Routes
📦 Installation
Clone Repository
git clone https://github.com/your-username/IMS-Final-project.git
cd IMS-Final-project
🚀 Frontend Setup
cd frontend
Install Dependencies

npm install
Run Development Server

npm run dev
Frontend URL

http://localhost:3000
🚀 Backend Setup
cd backend
Create Virtual Environment

python -m venv venv
Activate Environment

Windows

venv\Scripts\activate
Linux / Mac

source venv/bin/activate
Install Requirements

pip install -r requirements.txt
Run Server

python manage.py runserver
Backend URL

http://127.0.0.1:8000
🌐 API Integration
Frontend communicates with Django REST APIs.

Example:

GET /api/products/
POST /api/orders/
GET /api/users/
POST /api/contact/
📸 Screenshots
🔐 Admin Login


🏠 User Home


📊 Admin Dashboard


📈 Admin Dashboard Analytics


👤 User Dashboard


📈 Future Enhancements
📱 Mobile Application
🔔 Real-Time Notifications
📦 Inventory Forecasting
🤖 AI Analytics
📊 Advanced Reports
💳 Payment Gateway Integration
🤝 Contributing
Fork Repository
Create Feature Branch
Commit Changes
Push Changes
Create Pull Request
📄 License
This project is licensed under the MIT License.

👨‍💻 Developer
Venkateswarlu Vennampalli Hitesh Kumar S Ganesh Ramba Harinandan

🎓 Amrita Vishwa Vidyapeetham

📧 Contact: venkateswarlu4466@gmail.com

🔗 GitHub: https://github.com/Venkateswarlu1813/

⭐ If you like this project, don't forget to star the repository.

Made with ❤️ using Next.js + Django + PostgreSQL
