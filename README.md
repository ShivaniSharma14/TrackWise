# TrackWise

TrackWise is a full-stack personal productivity application for tracking daily habits and managing expenses in one workspace.

- **Backend:** Django 5.2 + Django REST Framework
- **Frontend:** React 19 + TypeScript + Vite
- **Database:** SQLite for local development and PostgreSQL-compatible databases in production
- **Authentication:** JWT access and refresh tokens
- **UI:** Tailwind CSS, Lucide icons, and responsive layouts
- **Testing:** Django tests, TypeScript checks, Vite builds, and Playwright browser tests

## Features

### Habits

- Create, edit, deactivate, and delete daily habits
- Track habits by target value and unit:
  - Minutes
  - Count
  - Yes/no
- Log or update one check-in per habit per day
- Prevent future and pre-start-date logs
- View today's due, completed, and pending habits
- View current and longest streaks, completion rate, and a seven-day status timeline
- View perfect-day streaks, days with activity, and overall completion performance

### Expenses

- Create, edit, filter, and delete expense entries
- Record amount, date, category, merchant, and note
- Filter expenses by category, date range, and amount range
- Sort by date, amount, or creation time
- View the current and previous month's spending
- View category breakdown, top category, and month-over-month change
- View seven-day spending and six-month dashboard history
- View twelve-month analytics, average monthly spend, highest expense, and most frequent category

### Dashboard and analytics

- Combined habit and expense dashboard summary
- Today's habit completion and perfect-day streak
- Seven-day habit completion trend
- Seven-day daily spending chart
- Twelve-month expense trend
- Current-month category distribution
- Current-month spending behavior and month comparison
- Loading, retry, empty, and error states across data views

### Authentication and demo workspace

- Email/password registration and login
- Profile retrieval and updates
- JWT access-token refresh and session recovery
- Logout with refresh-token blacklisting
- One-click, isolated demo workspace with sample habits and 180 days of seeded data
- Demo reset and exit actions
- Two-hour demo workspace lifetime
- Demo data limits, write throttling, login throttling, and owner-scoped mutations
- Automatic return to login when a session is expired or invalid

## Architecture

```text
React 19 / TypeScript
        |
        | HTTP + Bearer JWT
        v
Django REST Framework
        |
        +-- accounts       Registration, profile, JWT, demo workspaces
        +-- habits         Habit and daily-log CRUD, streak and dashboard services
        +-- expenses       Expense CRUD, filters, statistics and analytics services
        +-- config.dashboard Combined dashboard and trend endpoints
        |
        v
Django ORM
        |
        v
SQLite / PostgreSQL
```

### Frontend structure

- `src/App.tsx` - application state, authentication bootstrap, routing by hash, data loading, and mutations
- `src/api/client.ts` - API configuration, persisted credentials, JWT refresh/retry behavior, and endpoint methods
- `src/components/` - landing, authentication, dashboard, habit, expense, analytics, settings, navigation, and editor views
- `src/types.ts` - shared API and domain interfaces
- `src/styles/` - application and landing-page styling
- `tests/` - Playwright demo-workspace browser tests

The frontend uses hash routes for public and authenticated screens:

- `#/` - landing page
- `#/login` - login
- `#/signup` - registration
- `#/demo` - demo entry
- `#/app` - authenticated application

The API client stores the base URL and JWT credentials in browser local storage. On a `401`, it sends the refresh token to the backend, saves a replacement access token, and retries the original request once.

### Backend structure

- `accounts/` - custom email-based user model, JWT views, profile, owner and demo helpers
- `habits/` - habit and habit-log models, serializers, viewsets, statistics and streak services
- `expenses/` - expense model, filters, viewsets, dashboard statistics and analytics services
- `config/dashboard.py` - combined dashboard and configurable progress/trend endpoints
- `config/urls.py` - top-level API routing

The API separates request handling from domain calculations:

- Models and serializers define persistence and validation.
- Viewsets and API views handle routes, permissions, filtering, and responses.
- Service modules calculate streaks, perfect-day summaries, spending trends, category breakdowns, and analytics.
- Owner-scoped querysets and the `IsOwner` permission prevent cross-user record access.

## Data model

### User

- Email-based login
- First name and last name
- `is_demo` flag for temporary workspaces

### Habit

- Name
- Daily frequency
- Positive target value
- Target unit: `MINUTES`, `COUNT`, or `BOOL`
- Start date
- Active status

### HabitLog

- Related habit
- Date
- Recorded value
- Optional note
- Unique constraint: one log per habit and date

Future logs and logs before a habit's start date are rejected. The log endpoint updates an existing habit/day record instead of creating duplicates.

### Expense

- Amount with two decimal places
- Date
- Category
- Optional merchant
- Optional note

Expenses are indexed by `(user, date)` and `(user, category)`.

## API reference

All application endpoints require JWT authentication except registration and login/demo login. Send `Authorization: Bearer <access-token>` on protected requests.

### Accounts

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/accounts/register/` | Register an account |
| `POST` | `/api/accounts/login/` | Obtain access and refresh tokens |
| `POST` | `/api/accounts/refresh/` | Refresh a demo or regular session |
| `POST` | `/api/accounts/logout/` | Blacklist a refresh token |
| `GET` | `/api/accounts/profile/` | Get the current profile |
| `PATCH` | `/api/accounts/profile/` | Update a regular user's profile |
| `POST` | `/api/accounts/demo/` | Create a temporary demo workspace |
| `POST` | `/api/accounts/demo/reset/` | Restore the demo's seeded data |

### Habits

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET`, `POST` | `/api/habits/` | List or create habits |
| `GET`, `PATCH`, `DELETE` | `/api/habits/{id}/` | Retrieve, update, or delete a habit |
| `GET` | `/api/habits/today/` | Get today's due habits and logs |
| `GET`, `POST`, `PATCH`, `DELETE` | `/api/habits/logs/` | Manage habit logs |
| `GET`, `POST` | `/api/habits/{habit_id}/logs/` | List or create logs for one habit |
| `GET` | `/api/habits/{id}/streak/` | Get current streak and today status |
| `GET` | `/api/habits/{id}/stats/` | Get long streak, completion rate, and seven-day status |
| `GET` | `/api/habits/dashboard/summary/` | Get detailed habit dashboard data |

### Expenses

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET`, `POST` | `/api/expenses/` | List or create expenses |
| `GET`, `PATCH`, `DELETE` | `/api/expenses/{id}/` | Retrieve, update, or delete an expense |
| `GET` | `/api/expenses/categories/` | Get supported categories |
| `GET` | `/api/expenses/stats/dashboard/` | Get dashboard expense statistics |
| `GET` | `/api/expenses/stats/analytics/` | Get detailed expense analytics |

Expense lists support these query parameters:

```text
?category=Food
&date_from=2026-01-01
&date_to=2026-01-31
&min_amount=100
&max_amount=500
&ordering=-date
```

Supported categories are `Food`, `Transport`, `Entertainment`, `Shopping`, `Utilities`, `Health`, and `Other`.

### Combined dashboard

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/dashboard/summary/` | Get habit and expense dashboard summaries |
| `GET` | `/api/dashboard/habit-progress/?days=7` | Get configurable habit progress |
| `GET` | `/api/dashboard/expense-trend/?days=7` | Get configurable expense trend |

## Local setup

Requirements:

- Python 3.12 recommended
- Node.js 22 recommended
- npm

### 1. Clone and configure the backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Create `backend/.env`:

```dotenv
SECRET_KEY=replace-with-a-long-random-secret
DEBUG=True
USE_SQLITE=True
```

Initialize and run Django:

```bash
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```

For PostgreSQL instead of SQLite:

```dotenv
SECRET_KEY=replace-with-a-long-random-secret
DEBUG=False
USE_SQLITE=False
DATABASE_URL=postgresql://user:password@localhost:5432/trackwise
```

PostgreSQL setup requires `psycopg` dependencies already listed in `requirements.txt`.

### 2. Configure and run the frontend

Open a second terminal:

```bash
cd frontend
npm ci
```

Create `frontend/.env.local` when the backend is not on the frontend's default local target:

```dotenv
VITE_API_BASE_URL=http://127.0.0.1:8000
```

Start Vite:

```bash
npm run dev
```

Open `http://127.0.0.1:3000`.

## Testing

From the backend:

```bash
cd backend
python manage.py test
```

For coverage:

```bash
coverage erase
coverage run --source=accounts,habits,expenses,config manage.py test
coverage report
```

From the frontend:

```bash
cd frontend
npm run lint
npm run build
```

Run Playwright browser tests with both servers running:

```bash
cd frontend
npx playwright install --with-deps chromium
npx playwright test
```

GitHub Actions runs the backend suite, frontend typecheck/build, and Playwright Chromium tests on pushes and pull requests to `main`.

## Demo workspace behavior

A demo visitor receives a new isolated user with:

- 180 days of deterministic sample habit logs
- Seeded expenses across all supported categories
- A two-hour lifetime
- At most 50 habits
- At most 500 expenses
- A 120-write/hour demo write throttle
- A 10-request/hour demo creation throttle
- A 20-request/hour demo reset throttle

Resetting deletes only the demo user's habits and expenses, then recreates the original sample data in one transaction. Demo profile editing is disabled.

Expired demo workspaces are rejected by authentication and refresh endpoints. An expired or stale workspace can also be removed with the account management command:

```bash
cd backend
python manage.py cleanup_demo_workspaces
```

DRF throttles use Django's configured cache. Use a shared cache backend when running multiple backend workers.

## Deployment notes

The repository includes a production-ready Django structure and deployment configuration files.

- Set `SECRET_KEY`, `DEBUG=False`, `USE_SQLITE=False`, and `DATABASE_URL` on the backend host.
- Configure allowed hosts and CORS origins for the deployed frontend and API domains.
- Run migrations during deployment:

  ```bash
  python manage.py migrate
  ```

- Serve Django with the configured `Procfile`/Gunicorn command or the platform equivalent.
- Set `VITE_API_BASE_URL` to the public backend URL before building the frontend.
- Build and deploy the frontend with:

  ```bash
  cd frontend
  npm ci
  npm run build
  ```

The backend's main application settings include the deployed frontend origin and Render API host. Add any additional frontend domain to `CORS_ALLOWED_ORIGINS` and `ALLOWED_HOSTS` before deployment.
