# Assumptions – RewardSphere

## Project Assumptions

1. Customers must register and log in to access customer-specific features.
2. Administrators have separate access to administrative functionality.
3. Customers earn loyalty points through valid product-code redemption.
4. Each product has a predefined points value.
5. Reward redemption requires sufficient available points.
6. Product, category, customer, and reward information is stored in an SQLite database.
7. Passwords are stored using secure password hashing rather than plain text.
8. The application is designed as an academic/demo project and not as a production payment platform.
9. The shopping cart is used for product selection and does not represent a completed payment or order unless a backend checkout process is implemented.
10. The application is intended to run locally using Python and Flask.

## Limitations

- No real payment gateway is integrated.
- No production hosting or deployment is assumed.
- Email verification is not assumed to be implemented.
- The system depends on its local SQLite database.
