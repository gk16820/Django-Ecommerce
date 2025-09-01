# Django Ecommerce 2

A comprehensive ecommerce web application built with Django. This project demonstrates user authentication, product management, shopping cart, and order processing features.

## Key Features

- User registration, login, and password management
- Product catalog with categories and variations
- Shopping cart and checkout
- Order history and management
- Admin dashboard for managing products, orders, and users
- Responsive UI using Bootstrap

## Directory Overview

- `accounts/` – User authentication and profiles
- `carts/` – Shopping cart logic
- `category/` – Product categories
- `orders/` – Order processing
- `store/` – Product listings and details
- `greatkart/` – Project settings and URLs
- `templates/` – HTML templates
- `static/` – CSS, JS, images

## Getting Started

1. Clone the repository
2. Create and activate a virtual environment:
   ```powershell
   python -m venv env
   .\env\Scripts\activate
   ```
3. Install dependencies:
   ```powershell
   pip install -r requirements.txt
   ```
4. Run migrations:
   ```powershell
   python manage.py migrate
   ```
5. Create a superuser:
   ```powershell
   python manage.py createsuperuser
   ```
6. Start the development server:
   ```powershell
   python manage.py runserver
   ```

## Access

- Main site: `http://127.0.0.1:8000/`
- Admin: `http://127.0.0.1:8000/admin/`

## License

This project is for educational use only.
