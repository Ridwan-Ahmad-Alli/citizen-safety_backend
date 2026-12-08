# Citizen Safety: Backend API

The REST API behind **Citizen Safety**, a platform that lets members of the public in Nigeria report incidents and raise emergency alerts to the emergency services who respond to them. The API stores reports, controls who can see and act on them, and pushes live updates to the responder dashboard.

The project was developed as my MSc Cyber Security dissertation, *A Software for Citizen Safety*, at Nottingham Trent University (2025), supervised by Dr Richard Otuka. It was designed with security and privacy built in from the start.

## The Citizen Safety platform

| Repository | Role |
|---|---|
| [citizen-safety_mobile_app](https://github.com/Ridwan-Ahmad-Alli/citizen-safety_mobile_app) | React Native app used by citizens to report incidents and emergencies |
| **citizen-safety_backend** (this repository) | FastAPI and PostgreSQL REST API that stores reports and enforces access control |
| [citizen-safety_admin_web](https://github.com/Ridwan-Ahmad-Alli/citizen-safety_admin_web) | Angular dashboard used by emergency services and administrators |

A demonstration of the responder dashboard is live at [citizen-safety.netlify.app](https://citizen-safety.netlify.app/auth/login).

## Features

- **Authentication:** registration, login, password reset by email, and signed JSON Web Tokens. Passwords are stored only as bcrypt hashes.
- **Role-based access control:** three roles, `citizen`, `emergency_service` and `admin`. Citizens can submit reports; only emergency services and administrators can validate, reject or act on them.
- **Incidents:** submission with GPS coordinates and optional media, filtering and search, validation or rejection, and dashboard statistics.
- **Emergencies:** urgent reports with their own workflow: validate, record action taken, reject.
- **Alerts:** trigger, resolve and cool-down actions for safety alerts.
- **Map data:** one endpoint returning the locations of incidents, alerts and emergencies.
- **Live notifications:** WebSocket channels that push new reports to the responder dashboard as they arrive.
- **Media storage:** photo, video and audio evidence uploaded to Cloudinary.

## Tech stack

- Python 3.12, [FastAPI](https://fastapi.tiangolo.com) and Uvicorn
- PostgreSQL through `asyncpg`
- `passlib` with bcrypt for password hashing, and PyJWT for tokens
- Cloudinary for media, Firebase Admin for device tokens, SMTP for password-reset emails
- Hosted on Render

## Project structure

```
main.py                    App setup, CORS, routers, start-up tasks
modules/auth/              Registration, login, current user, password reset
modules/incidents/         Incident reports
modules/emergency/         Emergency reports
modules/alerts/            Safety alerts
modules/map/               Map locations
modules/notifications/     WebSocket notifications
modules/shared/            Database connection, schema, email service, helpers
requirements.txt
```

Each module follows the same pattern: `router.py` defines the endpoints, `manager.py` holds the logic and access checks, `models.py` holds the request and response models, and `utils.py` holds helpers.

## API overview

All routes are under `/api`. Interactive documentation is generated automatically at `/docs` when the server is running.

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `GET /auth/me`, `POST /auth/forgot-password`, `POST /auth/reset-password` |
| Incidents | `POST /incidents/submit`, `GET /incidents/`, `GET /incidents/{id}`, `POST /incidents/{id}/validate`, `POST /incidents/{id}/reject`, `GET /incidents/stats/dashboard` |
| Emergencies | `POST /emergency/submit`, `GET /emergency/`, `GET /emergency/{id}`, `POST /emergency/{id}/validate`, `POST /emergency/{id}/action-taken`, `POST /emergency/{id}/reject`, `GET /emergency/stats/dashboard` |
| Alerts | `POST /alerts/trigger`, `GET /alerts/`, `GET /alerts/all`, `GET /alerts/{id}`, `POST /alerts/{id}/resolve`, `POST /alerts/{id}/cooldown` |
| Map | `GET /map/` |
| Notifications | `WS /notifications/ws`, `GET /notifications/all`, `POST /notifications/send-notice` |

## Getting started

You will need Python 3.12 and a PostgreSQL database.

```bash
git clone https://github.com/Ridwan-Ahmad-Alli/citizen-safety_backend.git
cd citizen-safety_backend
python -m venv venv
source venv/bin/activate        # on Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # then fill in your own values
uvicorn main:app --reload
```

The API starts at `http://localhost:8000`, and the documentation at `http://localhost:8000/docs`. The database tables are created automatically on first start.

### Environment variables

Configuration is read from a `.env` file, which is never committed. See `.env.example`:

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Long random string used to sign tokens |
| `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `FROM_EMAIL` | Email account used to send password-reset links |
| `FRONTEND_URL` | Address of the dashboard, used in reset links |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Media storage |
| `FIREBASE_CREDENTIALS` | Firebase service-account JSON, as a single line |

## Security and privacy

- Passwords are hashed with bcrypt and never stored or logged in plain text.
- Every protected route checks a signed token, and every sensitive action checks the user's role.
- All secrets come from environment variables; none are kept in the code.
- The hosted API is served only over HTTPS.
- The design follows the principles of the Nigeria Data Protection Act 2023, collecting only the data needed to respond to a report.

## Testing

The system passed all 29 of its functional test cases during the dissertation evaluation. In user acceptance testing with 18 participants, all rated it reliable and 17 (94%) said it served its purpose.

## Author

**Ridwan-Ahmad Opeyemi Alli**, MSc Cyber Security, Nottingham Trent University
GitHub: [@Ridwan-Ahmad-Alli](https://github.com/Ridwan-Ahmad-Alli)
