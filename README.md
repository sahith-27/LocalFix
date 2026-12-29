# LocalFix – Home Service Booking System

## Overview

LocalFix is a full-stack web application designed to
connect customers with local service professionals
for household services such as cleaning, plumbing,
carpentry, electrical repairs, and maintenance.

The platform provides separate interfaces for
customers, service professionals, and administrators
to manage service requests and appointments.

## Features

### Customer Module

- User registration and login
- Browse available home services
- Book home service appointments
- Manage and cancel service requests
- View appointment history
- Manage personal profile
- Submit ratings and feedback

### Service Provider Module

- Worker registration and login
- Profile management
- View assigned service requests
- Accept or reject service requests
- Update service completion status
- View customer feedback

### Admin Module

- Admin dashboard
- Manage customer accounts
- Verify and approve workers
- Add, edit, and delete service categories
- Manage countries, states, and cities
- View customer service requests
- Assign workers to service requests
- Monitor service status
- View customer feedback

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Backend programming |
| Django | Web framework |
| MySQL | Database management |
| HTML5 | Web page structure |
| CSS3 | Styling |
| JavaScript | Client-side functionality |
| Bootstrap | Responsive user interface |
| Git | Version control |
| GitHub | Source code management |
| Python-dotenv | Environment configuration |

## System Architecture

The application follows Django's MVT architecture.

- Model: Manages database tables and relationships.
- View: Handles business logic and user requests.
- Template: Displays the user interface.

## Project Structure

LocalFix/
    HomeServices_app/
        migrations/
        static/
        templates/
        admin.py
        models.py
        urls.py
        views.py
    LocalFix_project/
        settings.py
        urls.py
        asgi.py
        wsgi.py
    manage.py
    requirements.txt
    .gitignore
    README.md

## Database Models

- User
- Customer Profile
- Worker Profile
- Country
- State
- City
- Service Category
- Service Request
- Worker Response
- Feedback

## Application Workflow

1. Customer registers and logs in.
2. Customer browses available services.
3. Customer submits a service request.
4. Admin reviews the service request.
5. Admin assigns an available worker.
6. Worker accepts the assigned request.
7. Worker completes the service.
8. Customer submits feedback.

## Installation

### Prerequisites

- Python 3.12
- Django 5.2
- MySQL 8.0
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone https://github.com/sahith-27/LocalFix.git
cd LocalFix
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 3: Activate the Virtual Environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Linux or macOS:

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Create MySQL Database

```sql
CREATE DATABASE localfix_db;
```

### Step 6: Configure Environment Variables

Create a .env file in the project root directory.

```env
SECRET_KEY=your_generated_secret_key
DEBUG=True
DB_NAME=localfix_db
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_HOST=localhost
DB_PORT=3306
```

Generate a Django secret key using:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Never upload the .env file to GitHub.

### Step 7: Apply Database Migrations

```bash
python manage.py migrate
```

### Step 8: Create an Admin Account

```bash
python manage.py createsuperuser
```

### Step 9: Run the Application

```bash
python manage.py runserver
```

Open the application at:

http://127.0.0.1:8000/

## Security Features

- Django authentication
- Password hashing
- CSRF protection
- Environment-based credential management
- Sensitive files excluded using .gitignore

## Future Enhancements

- Online payment integration
- Real-time booking notifications
- Location-based service recommendations
- Advanced search and filtering
- Service pricing management
- REST API integration
- Mobile application support

## Maintainer

Sahith Kukkala

GitHub: https://github.com/sahith-27

## Acknowledgments

Adapted from the Home Service Django Project:
https://github.com/Mahaning/Home_Service_Django_Project

## License

The original project README declares the MIT License.
The original copyright and license notice should
be retained with the source code.