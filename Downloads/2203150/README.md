# Public Library Digital Catalog System

A complete MVP web application for a Public Library Digital Catalog System. 
Built using Python, Django, Bootstrap 5, and PostgreSQL (via Supabase).

## Features

- **User Authentication:** Custom Member IDs, role-based access (User/Admin).
- **Admin Dashboard:** Manage books (Add, Change Quantity, Delete), manage users, and handle borrowing requests.
- **User Dashboard:** Find books, add to cart, submit borrow requests, and view currently borrowed books.
- **Cart System:** Persistent cart with quantity validation against available stock.
- **Inventory Management:** Automatic synchronization of available quantities when borrowing requests are approved.

## Technology Stack

- **Backend:** Python, Django
- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5
- **Database:** PostgreSQL (Hosted via Supabase) / SQLite (Fallback for development)

## Project Structure

- `accounts/`: User management, custom authentication, and profiles.
- `catalog/`: Book and Author models, searching, and admin book management.
- `library/`: Cart management, borrow requests, and dashboards.
- `templates/`: Global Bootstrap 5 HTML templates.
- `config/`: Django project settings.

## Setup Instructions

### 1. Supabase Database Setup

This project uses an online PostgreSQL database hosted by Supabase. You do not need to install MySQL, XAMPP, or a local PostgreSQL server.

1. Go to [Supabase](https://supabase.com/) and create a free account.
2. Click **New Project** and select your organization.
3. Give your project a name and a strong database password.
4. Wait for the database to be provisioned (usually takes a few minutes).
5. Once ready, go to **Project Settings -> Database** to find your connection details.

### 2. Environment Variables

1. Copy `.env.example` to `.env`:
   - Mac/Linux: `cp .env.example .env`
   - Windows: `copy .env.example .env`
2. Open `.env` and fill in your Supabase credentials:
   ```env
   SUPABASE_DB_NAME=postgres
   SUPABASE_DB_USER=postgres
   SUPABASE_DB_PASSWORD=your-secure-password
   SUPABASE_DB_HOST=db.your-project-ref.supabase.co
   SUPABASE_DB_PORT=5432
   ```
   *(If you leave these blank, the app will fall back to a local SQLite database for quick testing.)*

### 3. Installation

1. Create a virtual environment:
   - Mac/Linux: `python3 -m venv venv`
   - Windows: `python -m venv venv`
2. Activate the virtual environment:
   - Mac/Linux: `source venv/bin/activate`
   - Windows: `venv\Scripts\activate`
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### 4. Database Migration

Run the following command to create tables in your database:
```bash
python manage.py makemigrations
python manage.py migrate
```

### 5. Load Sample Data

To easily test the application, load the sample data (which creates an admin, two users, and some books):
```bash
python manage.py load_sample_data
```

**Sample Accounts:**
- Admin: ID `LIB000001` / Password `adminpassword`
- User 1: ID `LIB000002` / Password `user1password`
- User 2: ID `LIB000003` / Password `user2password`

### 6. Run the Application

Start the local development server:
```bash
python manage.py runserver
```
Visit `http://127.0.0.1:8000/` in your browser.

## Testing

To run the automated test suite covering core workflows (registration, cart limits, borrow logic, and inventory constraints):
```bash
python manage.py test
```
