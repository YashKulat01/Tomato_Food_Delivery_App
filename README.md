Domato / Tomato Food Delivery App
==================================

This project is a full-stack food delivery app built with React and Spring Boot. Users can create an account, browse the menu, build a cart, place an order, pay through Razorpay, and check order progress. Admin users manage food items and update orders.

Features
--------

Customer features
~~~~~~~~~~~~~~~~~

- Register and log in
- Browse food items by category
- View food name, image, description, and price
- Add and remove items from a cart
- Enter delivery address and place an order
- Pay using Razorpay
- View order history and current order status
- Log out and clear the browser session

Admin features
~~~~~~~~~~~~~~

- Role-based admin access
- Add food items with an uploaded image
- View and delete food items
- View all customer orders
- Confirm, prepare, deliver, or cancel an order

Technology stack
----------------

Frontend
~~~~~~~~

- React 19
- Vite
- React Router
- Axios
- React Toastify
- Plain CSS

Backend
~~~~~~~

- Java
- Spring Boot
- Spring Security
- Spring Data JPA / Hibernate
- Spring Mail
- JWT authentication
- Razorpay Java SDK
- MySQL
- ModelMapper
- Lombok

Project structure
-----------------

```text
Tomato_Food_Delivery_App/
|-- README.md
|-- BackEnd/
|   |-- src/main/java/com/project_domato/
|   |   |-- config/          => Startup data and web configuration
|   |   |-- controller/      => REST API endpoints
|   |   |-- dtos/            => API request/response objects
|   |   |-- Entities/        => JPA database entities
|   |   |-- enums/           => Roles, categories, order and payment statuses
|   |   |-- exception/       => Application exceptions
|   |   |-- repositories/    => Database access interfaces
|   |   |-- security/        => JWT and Spring Security configuration
|   |   |-- serviceImpls/    => Business logic implementations
|   |   `-- services/        => Business logic interfaces
|   |-- src/main/resources/
|   |   `-- application.properties
|   `-- uploads/             => Uploaded food images
`-- FrontEnd/
    |-- public/
    `-- src/
        |-- Components/      => Shared UI and application context
        |-- Pages/           => Customer pages
        |-- admin/           => Admin layout and pages
        |-- assets/          => Images and static assets
        |-- utils/           => Category mapping and helpers
        |-- api.jsx          => Axios API configuration
        `-- App.jsx          => Customer and admin routes
```

How the application works
-------------------------

1. The React frontend calls the Spring Boot REST API.
2. Spring Security protects API operations using JWT authentication.
3. Users are created with one of the application roles:
   - `ROLE_USER`
   - `ROLE_ADMIN`
4. The backend reads and writes application data in MySQL.
5. The cart stores selected food items and quantities for a user.
6. Checkout creates an order and saves the delivery address.
7. Razorpay creates a payment order.
8. After successful payment verification, the payment is marked successful, the order is placed, and an order email is sent.
9. Failed or dismissed payments mark the payment as failed and the order as cancelled.

Prerequisites
-------------

Install the following before running the project:

- Java 25
- Maven or the included Maven Wrapper
- Node.js and npm
- MySQL
- A Razorpay account if payment testing is required
- An SMTP mail account if order email delivery is required

Configuration
-------------

Configuration is read from `BackEnd/src/main/resources/application.properties`.

Before running the project, configure the following locally:

| Configuration area | Required settings |
|---|---|
| Database | Connection URL and database credentials |
| JWT | Signing secret and token expiration |
| File uploads | Upload directory |
| Payment | Payment provider key and secret |
| Email | SMTP connection and authentication settings |

Keep real credentials out of this README and source files. Use environment variables or a secret manager for local and production values. Rotate any secret that has previously been committed to Git.

The frontend currently uses `http://localhost:8080` as the backend URL and allows the local Vite URL for CORS.

Database setup
--------------

1. Start MySQL.
2. Create a database for the application.
3. Set the JDBC URL and credentials in the backend configuration.
4. Hibernate uses schema update mode, so JPA entities can create or update tables.

On startup, the backend also initializes:

- Food categories
- User roles
- An initial admin account

Before deploying, change or disable the seeded admin account and do not publish its login details.

Run the backend
---------------

From the project root:

```powershell
cd BackEnd
.\mvnw.cmd spring-boot:run
```

The backend runs at:

```text
http://localhost:8080
```

Uploaded food images are served from the `/uploads` path.

Run the frontend
----------------

Open a second terminal:

```powershell
cd FrontEnd
npm install
npm run dev
```

Vite normally opens the application at:

```text
http://localhost:5173
```

Main frontend routes
--------------------

| Route | Access | Purpose |
|---|---|---|
| `/` | Public | Home page and food menu |
| `/cart` | Public UI; cart requires login | Cart details |
| `/placeOrder` | Logged-in user | Delivery information and checkout |
| `/payment/:orderId` | Logged-in user | Razorpay checkout |
| `/my-orders` | Logged-in user | Current user's order history |
| `/admin/add` | Admin | Add food item |
| `/admin/list` | Admin | View or delete food items |
| `/admin/orders` | Admin | View and update all orders |

The frontend stores the JWT and the logged-in user in browser `localStorage`. Axios adds the JWT to every API request.

REST API overview
-----------------

All endpoints are prefixed from `http://localhost:8080`.

Authentication and users
~~~~~~~~~~~~~~~~~~~~~~~~

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/users/register` | Register a user |
| `POST` | `/auth/login` | Log in and receive a JWT |
| `GET` | `/users/all_users` | List users; admin only |
| `GET` | `/users/role/{role}` | Find users by role; admin only |
| `GET` | `/users/get_user/{email}` | Find a user by email; admin only |
| `DELETE` | `/users/del_user/{email}` | Delete a user; admin only |

Food and categories
~~~~~~~~~~~~~~~~~~~

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/food/get_foods` | List all food items |
| `GET` | `/food/get_food/{category}` | List items by category |
| `POST` | `/food/add_food` | Add a food item as JSON; admin only |
| `POST` | `/food/add_food_with_image` | Add a food item with a multipart image; admin only |
| `DELETE` | `/food/del_food/{name}` | Delete a food item; admin only |
| `POST` | `/admin/add_cate` | Add a category; admin only |
| `GET` | `/admin/catgs` | List categories; admin only |
| `DELETE` | `/admin/del_catg/{category}` | Delete a category; admin only |

Food categories include:

- `Salad`
- `Rolls`
- `Deserts`
- `Sandwich`
- `Cake`
- `Pure Veg`
- `Pasta`
- `Noodles`

The backend category enum names are internal values; the frontend category mapping converts them for display and API requests.

Cart
~~~~

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/cart/add_cart` | Add or increase a cart item |
| `GET` | `/cart/get_cart/{userId}` | Get a user's cart |
| `GET` | `/cart/all_carts` | List carts |
| `DELETE` | `/cart/remove_item` | Remove an item or decrement it |
| `DELETE` | `/cart/clr_cart/{cartId}` | Clear a cart |
| `DELETE` | `/cart/del_cart/{cartId}` | Delete a cart |

Orders
~~~~~~

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/orders/place/{userId}` | Place an order with a delivery address |
| `GET` | `/orders/get_orders/{userId}` | Get a user's orders |
| `GET` | `/orders/get_order/{orderId}` | Get one order |
| `GET` | `/orders/get_all` | Get all orders; admin only |
| `GET` | `/orders/by_status/{status}` | Filter orders by status; admin only |
| `PUT` | `/orders/{orderId}/confirm` | Confirm an order; admin only |
| `PUT` | `/orders/{orderId}/prepare` | Mark an order as preparing; admin only |
| `PUT` | `/orders/{orderId}/deliver` | Mark an order as delivered; admin only |
| `PUT` | `/orders/{orderId}/cancel` | Cancel an order; admin only |
| `DELETE` | `/orders/del_order/{orderId}` | Delete an order; admin only |

Order statuses:

- `PLACED`
- `CONFIRMED`
- `PREPARING`
- `DELIVERED`
- `CANCELLED`

Payments
~~~~~~~~

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/razorpay/create/{orderId}` | Create a Razorpay payment order |
| `POST` | `/razorpay/verify` | Verify payment and complete the order |
| `POST` | `/razorpay/fail` | Mark failed or dismissed payment |
| `POST` | `/payments/add/{orderId}` | Add payment information |
| `GET` | `/payments/{paymentId}` | Get payment details |
| `GET` | `/payments/by_status/{status}` | Filter payments by status |

Payment statuses:

- `PENDING`
- `SUCCESS`
- `FAILED`
- `REFUNDED`

Main database models
---------------------

- `User`: account name, email, password, phone number, and role
- `Role`: user role
- `Address`: first name, last name, email, phone, street, city, state, postal code, and country
- `Category`: available food category
- `Food`: name, description, price, image path, and category
- `Cart`: cart belonging to a user
- `CartItems`: food item and quantity inside a cart
- `Order`: user, address, order date, total amount, status, and ordered items
- `OrderItems`: food snapshot, quantity, and price for an order
- `Payment`: order, amount, method, status, Razorpay IDs, and payment date

Security behavior
-----------------

- Registration and login are public.
- JWT is required for protected endpoints.
- Admin routes require `ROLE_ADMIN`.
- Cart operations require a user or admin according to the HTTP operation.
- Order placement and payment operations require authentication.
- Public food reads and uploaded images are accessible without login.
- CSRF is disabled because the API uses JWT-based stateless authentication.
- CORS is configured for local frontend origins.

For production, add stricter CORS settings, HTTPS, password rules, centralized error handling, stronger authorization checks, and secure environment-based configuration.

Typical user flow
-----------------

1. Register or log in.
2. Open the home page.
3. Select a category or browse all food.
4. Add items to the cart.
5. Open the cart and proceed to checkout.
6. Enter delivery details.
7. Place the order.
8. Complete Razorpay payment.
9. View the order under **My Orders**.

Typical admin flow
------------------

1. Log in with an account that has the admin role.
2. Open `/admin/add`.
3. Add a food item and upload an image.
4. Open `/admin/list` to review or delete menu items.
5. Open `/admin/orders` to confirm, prepare, deliver, or cancel orders.

Build and test
--------------

Build the frontend:

```powershell
cd FrontEnd
npm run build
```

Run frontend lint checks:

```powershell
npm run lint
```

Run backend tests:

```powershell
cd BackEnd
.\mvnw.cmd test
```

Build the backend package:

```powershell
.\mvnw.cmd clean package
```

Security reminder
-----------------

Before publishing or sharing this repository:

- Remove real credentials from `application.properties`.
- Remove any credentials already found in build outputs or Git history.
- Rotate database, SMTP, JWT, and Razorpay secrets.
- Do not add real customer, payment, or mail data to test files.
- Use test-mode payment credentials only in local development.