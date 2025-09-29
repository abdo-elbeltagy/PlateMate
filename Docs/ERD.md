# ERDiagram

    USER {
        UUID id PK
        string name
        string email
        string password
        string role
        string phone_number
        timestamp created_at
        timestamp updated_at
    }

    RESTAURANT {
        UUID id PK
        string name
        UUID owner_id FK
        string address
        string phone_number
        timestamp created_at
        timestamp updated_at
    }

    MENU_ITEM {
        UUID id PK
        UUID restaurant_id FK
        string name
        string description
        decimal price
        string image_url
        boolean available
        timestamp created_at
        timestamp updated_at
    }

    ORDER {
        UUID id PK
        UUID customer_id FK
        UUID restaurant_id FK
        UUID driver_id FK
        string status
        decimal total_amount
        string payment_status
        timestamp created_at
        timestamp updated_at
    }

    ORDER_ITEM {
        UUID id PK
        UUID order_id FK
        UUID menu_item_id FK
        int quantity
        decimal price
        timestamp created_at
        timestamp updated_at
    }

    DELIVERY {
        UUID id PK
        UUID order_id FK
        UUID driver_id FK
        timestamp pickup_time
        timestamp delivery_time
        string status
        string current_location
    }

    PAYMENT {
        UUID id PK
        UUID order_id FK
        decimal amount
        string payment_method
        string status
        string transaction_id
        timestamp created_at
        timestamp updated_at
    }

## PlateMate Entity Relationships

User → Restaurant: A user (restaurant owner) owns one or more restaurants.

Restaurant → MenuItem: A restaurant has one or more menu items.

User → Order (Customer): A user (customer) places one or more orders.

Restaurant → Order: A restaurant receives one or more orders.

User → Order (Driver): A user (driver) delivers one or more orders.

Order → OrderItem: An order contains one or more order items.

MenuItem → OrderItem: A menu item can be included in one or more order items.

Order → Delivery: An order is tracked by one delivery.

User → Delivery: A user (driver) delivers one or more deliveries.

Order → Payment: An order is paid via one payment.
