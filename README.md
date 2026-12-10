# 🚗 SKHULELE CAR WASH & FOOD ORDERING SYSTEM

**A Digital Car Wash Booking and Food Ordering Application**



\


## 📌 Project Overview

SKHULELE CAR WASH & FOOD ORDERING SYSTEM is a software application designed to modernise traditional car wash businesses by allowing customers to conveniently order car wash services and purchase food products through a digital platform.

The application provides customers with an easy way to book car wash services, browse available food products, place orders and track their order status.

The system also provides an administrative dashboard where business owners can manage bookings, food products, customer orders and daily sales.

The main objective is to improve customer convenience, business efficiency and digital service delivery.

## 🎯 Project Objectives

- Digitise car wash service bookings.
- Allow customers to order food and snacks.
- Reduce waiting times and manual order processing.
- Improve customer experience.
- Manage business operations through one centralised system.
- Generate daily sales and business performance reports.

## ✨ Key Features

### 1. Customer Management

- Customer registration and login.
- Secure authentication.
- Customer profile management.
- View previous orders and bookings.

### 2. Car Wash Booking System

Customers can select from available car wash services.

Example services:

| Service           | Description                     |
| ----------------- | ------------------------------- |
| Basic Wash        | Exterior vehicle cleaning       |
| Full Wash         | Interior and exterior cleaning  |
| Premium Wash      | Detailed vehicle cleaning       |
| Interior Cleaning | Vacuuming and interior cleaning |

Customers can:

- Select a car wash package.
- Provide vehicle details.
- Choose a preferred booking time.
- Submit their booking.
- View booking status.

### 3. Food Ordering System

Customers can browse and purchase food products while their vehicles are being washed.

Example products:

| Product | Category      |
| ------- | ------------- |
| Popcorn | Snacks        |
| Russian | Fast Food     |
| Chips   | Snacks        |
| Sweets  | Confectionery |

Customers can:

- Browse available products.
- View product prices.
- Add products to their shopping cart.
- Increase or decrease quantities.
- Calculate their total purchase.
- Submit food orders.

### 4. Shopping Cart and Checkout

The system combines customer selections into an order summary.

Customers can:

- Review selected car wash services.
- Review food purchases.
- Calculate the total amount.
- Confirm their orders.
- Receive an order reference number.

### 5. Order Tracking

Customers can monitor the progress of their orders.

Example order statuses:

- Pending
- Confirmed
- In Progress
- Ready for Collection
- Completed
- Cancelled

### 6. Administrator Dashboard

Business administrators can:

- Manage customer accounts.
- Add, update and remove car wash services.
- Manage food products and prices.
- View incoming bookings.
- Process customer orders.
- Monitor daily sales.
- Generate business reports.

## 🛠️ Technology Stack

The planned technology stack:

| Technology            | Purpose                   |
| --------------------- | ------------------------- |
| C#                    | Main programming language |
| ASP.NET Core Web API  | Backend development       |
| Entity Framework Core | Database operations       |
| SQL Server            | Relational database       |
| HTML5                 | Web structure             |
| CSS3                  | User interface styling    |
| JavaScript            | Frontend interactivity    |
| Bootstrap             | Responsive design         |
| Git & GitHub          | Version control           |

## 🗄️ Database Design

The proposed relational database will contain the following tables:

1. Customers
2. Vehicles
3. CarWashServices
4. Bookings
5. Products
6. Categories
7. FoodOrders
8. FoodOrderItems
9. Payments
10. Administrators

The database will maintain relationships between customers, bookings, services, products and transactions.

## 🔄 System Workflow

1. Customer registers or logs in.
2. Customer selects a car wash service.
3. Customer provides vehicle information.
4. Customer browses the food menu.
5. Customer adds food products to the cart.
6. System calculates the total amount.
7. Customer confirms the order.
8. Administrator receives the booking and food order.
9. Administrator updates the order status.
10. Customer tracks the order until completion.

## 📁 Proposed Project Structure

```text
SkhuleleCarWash/
│
├── Backend/
│   ├── Controllers/
│   ├── Models/
│   ├── DTOs/
│   ├── Services/
│   ├── Data/
│   ├── Middleware/
│   └── Program.cs
│
├── Frontend/
│   ├── HTML/
│   ├── CSS/
│   ├── JavaScript/
│   └── Images/
│
├── Database/
│   ├── Schema.sql
│   └── SeedData.sql
│
├── Documentation/
│
├── Tests/
│
└── README.md
```

## 🔐 Security Considerations

- Secure user authentication.
- Password hashing.
- Role-based access control.
- Input validation.
- Protection against SQL injection.
- Secure handling of customer information.
- Server-side price verification.

## 🚀 Future Improvements

- Online payment integration.
- WhatsApp order notifications.
- Real-time booking updates.
- Customer reviews and ratings.
- Loyalty and rewards programme.
- Sales analytics dashboard.
- Mobile application.
- Inventory management.

## 💻 Installation and Setup

### Prerequisites

- Visual Studio 2022 or later.
- .NET SDK.
- SQL Server.
- SQL Server Management Studio.
- Git.

### Clone the repository

```bash
git clone https://github.com/Skosana96/SkhuleleCarWash.git
```

### Navigate to the project

```bash
cd SkhuleleCarWash
```

### Restore dependencies

```bash
dotnet restore
```

### Run the application

```bash
dotnet run
```

*Note: Database configuration, migrations and frontend setup will be added during development.*

## 🎓 Project Purpose

This project is being developed as a practical software engineering portfolio project to demonstrate skills in:

- Object-Oriented Programming.
- RESTful API development.
- Database design and management.
- Full-stack software development.
- Business process automation.
- System analysis and design.
- Problem-solving and software architecture.

## 👨‍💻 Developer

**Developer:** Mthokozisi Skosana

**Qualification:** Diploma in IT Software Development – Belgium Campus

**Technical Interests:** Software Engineering, Backend Development, Database Development and Business Information Systems.

## 📌 Project Status

Currently in development.

The project will be developed incrementally, beginning with database design, backend API development, customer functionality and administrator management.

---

**Building practical technology solutions for real-world businesses.**

*SKHULELE CAR WASH & FOOD ORDERING SYSTEM*

