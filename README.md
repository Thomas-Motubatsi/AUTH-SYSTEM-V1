# Auth System

A full-stack authentication and IT ticket management application. The backend is a Django REST API, and the frontend is a React application built with Vite.

## Features

- User registration, login, and token-based authentication
- Password reset by email
- Role-based user and technician management
- Ticket creation, assignment, updates, and history
- Notifications for ticket activity

## Project structure

```text
Backend/
  auth/       Django project configuration, settings, and root URLs
  users/      Custom user model, authentication, and user API
  tickets/    Ticket, activity, and notification models and API
  manage.py   Django management commands
frontend/
  frontend/   React and Vite application
requirements.txt
README.md
```

### Backend: `auth`

`Backend/auth` is the Django project, not the user-facing authentication app. It configures installed Django and REST Framework apps, the custom user model, token authentication, CORS, MySQL, email, and the root API routes. It also mounts the admin, logout, password-reset, user, and ticket URLs.

### Backend: `users`

`Backend/users` owns the custom user account and account-related API. Users sign in with their unique email address. The model includes a role (`STAFF`, `IT_STAFF`, or `IT_ADMIN`), and the API provides registration, login, and user management. Password-reset emails are generated using the configured SMTP settings.

### Backend: `tickets`

`Backend/tickets` provides the IT support ticket API. A ticket records its title, description, category, priority, status, department, location, creator, and optional assigned technician. It also stores resolution details and optional AI-generated summary and suggested-priority fields. Ticket activity records changes such as creation, assignment, and status updates; notifications are delivered to users and can be marked read.

Ticket routes are mounted under `/api/tickets/`. The user API is mounted at the root and includes the registration, login, and user routes. Password-reset routes are under `/api/password_reset/`; logout routes are `/logout/` and `/logoutall/`.

### Frontend

`frontend/frontend` is a React single-page application using Vite, React Router, and Material UI. It includes login, registration, password-reset, home, ticket portal, and user-management pages. Protected routes require a saved authentication token. The shared Axios client attaches that token to API requests and redirects to login when the API responds with an unauthorized status.

The frontend API client currently targets `http://localhost:8000/`. The Django CORS configuration allows local frontend origins on ports 5173 and 5174.

### Full-stack request flow

1. The browser loads the React app from the Vite development server.
2. The app sends JSON API requests to the Django server.
3. Django routes each request to the `users` or `tickets` API and enforces authentication and permissions.
4. The backend reads and writes application data in MySQL.
5. For password resets, Django sends an email through the configured SMTP server; the reset link opens the frontend.
6. API responses update the frontend views, including tickets, ticket history, and notifications.

## Requirements

- Python 3.12 or newer
- Node.js and npm
- MySQL server

The root `requirements.txt` contains the Python dependencies for the backend. `Backend/auth/requirements.txt` contains the dependencies for the Django project in the `auth` folder. Frontend dependencies are declared in `frontend/frontend/package.json` and locked in `frontend/frontend/package-lock.json`.

## Setup

### 1. Configure the backend

Create and activate a Python virtual environment from the repository root, then install the backend dependencies:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create a MySQL database and user, then create `Backend/.env` with the following values:

```dotenv
DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_HOST=localhost
DB_PORT=3306

EMAIL_HOST_USER=your_email@gmail.com
EMAIL_HOST_PASSWORD=your_email_app_password
FRONTEND_URL=http://localhost:5173
```

The database variables are required. Email settings are used by password reset; `FRONTEND_URL` defaults to `http://localhost:5173`. The `.env` file is ignored by Git; do not commit credentials.

Run database migrations and start the API:

```powershell
cd Backend
python manage.py migrate
python manage.py runserver
```

The API is available at `http://localhost:8000/`.

### 2. Start the frontend

In another terminal:

```powershell
cd frontend/frontend
npm ci
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

## Development

- Run backend tests from `Backend/` with `python manage.py test`.
- Run the frontend linter from `frontend/frontend/` with `npm run lint`.
- Create an administrator account from `Backend/` with `python manage.py createsuperuser`.

The current backend settings are configured for local development. Review Django's deployment checklist and move sensitive settings, including the Django secret key, into secure environment configuration before deploying.
