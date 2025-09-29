# PlateMate – Product Requirements Document (PRD)

## 1. Product Overview
PlateMate is a food delivery platform that connects customers with local restaurants and delivery drivers.

The application allows:
- Customers to browse restaurants, place food orders, and track deliveries in real-time.
- Restaurants to manage menus and incoming orders.
- Drivers to handle deliveries efficiently.
- Admins to oversee the platform and resolve disputes.

## 2. Goals and Objectives
- Provide an intuitive platform for customers to order food from nearby restaurants.
- Enable restaurants to manage their digital storefronts and orders seamlessly.
- Ensure real-time tracking of delivery drivers for transparency and efficiency.
- Support secure authentication, authorization, and payment processes.
- Build a scalable backend using Spring Boot with PostgreSQL, RabbitMQ, and WebSocket support.

## 3. Scope
PlateMate will serve the following user groups:
- **Customers**: Browse, order, pay, and track deliveries.
- **Restaurants**: Manage menus, orders, and order statuses.
- **Delivery Drivers**: Accept tasks, update status, and navigate to customers.
- **Admins**: Oversee the system, handle disputes, and manage platform data.

## 4. User Stories

### Customers
- As a customer, I want to sign up/log in securely, so I can manage my account.
- As a customer, I want to browse nearby restaurants and menus, so I can choose what to order.
- As a customer, I want to add items to a cart and place an order, so I can get food delivered.
- As a customer, I want to pay securely, so my transactions are safe.
- As a customer, I want to track my order in real-time, so I know when it will arrive.

### Restaurants
- As a restaurant owner, I want to register my restaurant, so customers can order from me.
- As a restaurant owner, I want to upload and update menus, so I can showcase dishes.
- As a restaurant owner, I want to receive and manage orders, so I can prepare food on time.

### Delivery Drivers
- As a driver, I want to sign up and verify my profile, so I can deliver orders.
- As a driver, I want to receive new delivery tasks, so I can choose to accept them.
- As a driver, I want to update my delivery status, so customers know when to expect food.

### Admin
- As an admin, I want to manage users, restaurants, and orders, so I can keep the system reliable.
- As an admin, I want to handle complaints/disputes, so I can maintain customer satisfaction.

## 5. Functional Requirements
- Secure authentication/authorization using JWT (Spring Security OAuth2 JOSE).
- Role-based access control (Customer, Restaurant, Driver, Admin).
- Real-time order updates and tracking (WebSocket).
- Payment integration (Stripe/PayPal for MVP).
- Notifications (email/SMS for order updates).
- Order lifecycle: **Placed → Accepted → Being Prepared → Out for Delivery → Delivered**.

## 6. Non-Functional Requirements
- **Scalability**: Handle thousands of concurrent users.
- **Performance**: API response times < 200ms under normal load.
- **Security**: HTTPS, hashed passwords, secure JWT handling.
- **Reliability**: 99.9% uptime for critical services.
- **Extensibility**: Modular architecture for new features (e.g., discounts, loyalty points).

## 7. Tech Stack
- **Backend**: Spring Boot (Java 17), Spring Security, OAuth2 Resource Server, JWT
- **Database**: PostgreSQL
- **Messaging**: RabbitMQ
- **Real-Time Updates**: WebSocket
- **Frontend (future)**: React/Next.js (web), React Native (mobile)
- **Infrastructure**: Docker, Kubernetes (future), AWS or similar

## 8. MVP Roadmap
1. **Phase 1**: Authentication & basic roles (Customer, Restaurant, Driver, Admin).
2. **Phase 2**: Restaurant & menu management.
3. **Phase 3**: Order placement and lifecycle handling.
4. **Phase 4**: Driver assignment and real-time tracking.
5. **Phase 5**: Payment integration & notifications.  
