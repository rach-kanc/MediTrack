# MediTrack

MediTrack is a Flask-based hospital inventory management project for tracking medical equipment, medicines, and general surgery items. It includes dashboards, alerts, reports, search, and basic inventory operations using a MySQL database.

This project was built for Techvyom 2025 at SRMS-CET, Bareilly.

## Features

- Manage equipment inventory
- Manage medicine stock
- Manage general surgery equipment
- View alerts for low stock, expiring medicines, and maintenance due
- Generate summary reports
- Search across inventory records

## Tech Stack

- Python
- Flask
- MySQL
- HTML templates
- CSS and static assets

## Project Structure

- `vyom.py` - main Flask application
- `templates/` - HTML templates
- `static/` - CSS, JavaScript, and other static assets
- `.env` - local environment variables for database credentials

## Setup

1. Create and activate a Python virtual environment.
2. Install the required packages:

```bash
pip install flask mysql-connector-python
```

3. Update the `.env` file with your MySQL credentials.
4. Run the application:

```bash
python vyom.py
```

5. Open the app in your browser at `http://127.0.0.1:5000`.

## Notes

- The app initializes the database automatically if required tables are missing.
- Sample data can be seeded for demo/testing purposes.
- Keep `.env` private and do not commit it to version control.
