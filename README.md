# Airlines Reservation System

<div align="center">
  <img src="static/assets/default/img/wallpaper.jpg" alt="Airlines Reservation System" width="100%">
</div>

A Django-based airline reservation and flight management system for searching flights, creating passenger reservations, and maintaining airlines, airports, flights, and reservation records from an administrative dashboard.

## Features

- Public flight search by origin, destination, and departure date
- Reservation form for business and economy class seats
- Passenger details and reservation status management
- Airline management with logo uploads
- Airport management
- Flight management with schedules, aircraft codes, seat counts, and class prices
- Available seat calculations based on active reservations
- Staff authentication and profile management
- Django admin integration
- Responsive Bootstrap interface

## Tech Stack

- **Backend:** Django
- **Database:** SQLite
- **Frontend:** Django templates, HTML, CSS, JavaScript
- **UI:** Bootstrap, Select2, Font Awesome
- **Media:** Pillow and Django QR Code

## Project Structure

```text
Airlines-Reservation-System/
├── armsApp/
│   ├── migrations/
│   ├── templates/
│   ├── admin.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── django_arms/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── media/
├── static/
├── db.sqlite3
├── manage.py
└── requirements.txt
```

## Getting Started

### Prerequisites

- Python 3.12 or later
- pip
- A virtual environment tool

### Windows Setup

1. Open PowerShell and clone or download the project:

```powershell
git clone <repository-url>
cd Airlines-Reservation-System
```

2. Create and activate a virtual environment:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks the activation script, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

4. Apply database migrations:

```powershell
python manage.py migrate
```

5. Create an administrator account:

```powershell
python manage.py createsuperuser
```

6. Start the development server:

```powershell
python manage.py runserver
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in a browser.

## Application Routes

| URL | Description |
| --- | --- |
| `/` | Public flight search |
| `/register` | Create a staff account |
| `/login` | Staff login |
| `/home` | Management dashboard |
| `/airline` | Airline management |
| `/airport` | Airport management |
| `/flight` | Flight management |
| `/reservation` | Reservation management |
| `/admin/` | Django administration |

## Data Model

- **Airlines:** airline name, logo, status, and active/delete state
- **Airport:** airport name and status
- **Flights:** airline, route, aircraft, schedule, seat capacity, and class pricing
- **Reservation:** flight, passenger, seat class, contact details, address, and status

Reservation statuses are:

- **Pending**
- **Confirmed**
- **Cancelled**

## Running Tests

```powershell
python manage.py test
```

Before committing changes, also run Django's system checks:

```powershell
python manage.py check
```

## Configuration Notes

- The project uses SQLite by default through `db.sqlite3`.
- Uploaded airline logos are stored in `media/airlines/`.
- Static assets are loaded from `static/`.
- The default timezone is `Asia/Manila`.

For a production deployment:

- Replace the hard-coded `SECRET_KEY` with an environment variable
- Set `DEBUG = False`
- Configure a restricted `ALLOWED_HOSTS` list
- Use PostgreSQL or another production database
- Configure persistent static and media storage
- Use a production WSGI/ASGI server and HTTPS

## License

No license file is currently included. Add one before distributing or publishing this project publicly.
