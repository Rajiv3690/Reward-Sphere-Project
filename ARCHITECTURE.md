# RewardSphere – System Architecture

## 1. Project Overview
RewardSphere is a customer loyalty rewards system built using Python Flask and SQLite. It allows customers to earn reward points through product-code redemption and redeem points for rewards, while administrators manage products, categories, rewards, and the system.

## 2. Technology Stack
- **Backend:** Python (Flask)
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript
- **Styling:** Custom CSS
- **Authentication:** Session-based authentication and password hashing

## 3. System Components

### Frontend
- HTML templates for user and admin pages.
- CSS for interface styling.
- JavaScript for client-side interactions.

### Backend
- Flask handles routes, requests, authentication, and application logic.
- Session management controls logged-in users and roles.
- Database operations manage users, products, categories, reward points, and transactions.

### Database
- SQLite stores application data.
- Tables support users, products, categories, rewards, and point transactions.

## 4. Application Flow
1. Users register or log in.
2. Customers access the customer dashboard and shop.
3. Customers interact with product and reward features.
4. Reward points are earned through product-code redemption.
5. Points can be redeemed for available rewards.
6. Administrators manage system data through the admin dashboard.

## 5. Security
- Passwords are stored using password hashing.
- Session-based authentication is used.
- Admin and customer access is separated by role.
- Environment variables are used for configuration where applicable.

## 6. Project Structure
- `app.py` – Main Flask application.
- `database.py` – Database functionality.
- `create_admin.py` – Admin account creation utility.
- `requirements.txt` – Python dependencies.
- `templates/` – HTML templates.
- `static/` – CSS and static assets.
- `tests/` – Testing files, if included.

## 7. Database
The SQLite database is used to store customer accounts, product information, categories, rewards, and loyalty point transactions.

## 8. Future Enhancements
- Online payment integration
