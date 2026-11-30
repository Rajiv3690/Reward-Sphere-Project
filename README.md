# RewardSphere – Customer Loyalty Rewards System

RewardSphere is a web-based customer loyalty rewards management system built using Python, Flask, and SQLite. It enables customers to earn loyalty points through product-code redemption and redeem those points for rewards, while administrators manage products, categories, rewards, and customer-related operations.

---

## Features

### Customer Features
- Customer registration and login.
- Secure password hashing.
- Customer dashboard.
- Browse available products.
- Add products to a shopping cart.
- Manage cart quantities and remove products.
- Product-code redemption.
- Earn loyalty points.
- View available reward points.
- Redeem rewards using points.

### Admin Features
- Admin login and dashboard.
- Manage products.
- Manage product categories.
- Manage rewards.
- Generate product redemption codes.
- Manage reward-related data.

### System Features
- Flask-based web application.
- SQLite database.
- Session-based authentication.
- Role-based access for customers and administrators.
- Responsive web interface.
- JavaScript-powered cart interface.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web framework |
| SQLite | Database |
| HTML5 | Web page structure |
| CSS3 | Styling and user interface |
| JavaScript | Client-side functionality |
| Werkzeug | Password hashing and security utilities |

---

## Project Structure

```text
Customer_Loyalty_Rewards/
│
├── app.py
├── database.py
├── create_admin.py
├── requirements.txt
├── README.md
├── ARCHITECTURE.md
├── AI_LOG.md
├── ASSUMPTIONS.md
│
├── templates/
│   ├── home.html
│   ├── register.html
│   ├── login.html
│   ├── dashboard.html
│   ├── admin_dashboard.html
│   └── shop.html
│
├── static/
│   └── css/
│       └── style.css
│
└── tests/
```

*The structure above represents the intended project organization; actual files may vary.*

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

Replace `YOUR_REPOSITORY_URL` with the URL of this GitHub repository.

### 2. Navigate to the Project Directory

```bash
cd Customer_Loyalty_Rewards
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open the Application

Open your browser and visit:

```text
http://127.0.0.1:5000
```

---

## How the System Works

1. Customers register and log in to the system.
2. Customers access their dashboard and shop.
3. Customers browse products and select items in the cart.
4. Customers redeem valid product codes to earn points.
5. Customers view their accumulated loyalty points.
6. Customers redeem available rewards using their points.
7. Administrators manage products, categories, rewards, and product codes.

---

## Database

RewardSphere uses SQLite for data storage.

The database supports the application's core functionality, including:

- User accounts.
- Products.
- Product categories.
- Rewards.
- Loyalty point transactions.
- Redemption-related data.

---

## Security

- Passwords are stored using password hashing.
- Session-based authentication is used.
- Customer and admin functionality is separated by roles.
- Configuration values can be managed using environment variables.

---

## Documentation

- **[Architecture](ARCHITECTURE.md)** – System architecture and components.
- **[AI Usage Log](AI_LOG.md)** – Documentation of AI assistance used during development.
- **[Assumptions](ASSUMPTIONS.md)** – Project assumptions and limitations.

---

## Limitations

- No real payment gateway is integrated.
- The shopping cart is for product selection and does not independently complete purchases.
- Production deployment and hosting are not included.
- Email verification is not assumed to be implemented.

---

## Future Improvements

- Online payment integration.
- Order processing and checkout.
- Email notifications.
- Advanced analytics.
- Deployment to a production server.

---

## Author

Developed as a customer loyalty rewards management project using Python Flask and SQLite.
