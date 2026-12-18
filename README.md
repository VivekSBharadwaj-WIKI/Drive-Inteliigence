# Drive Intelligence

Concept-stage B2B driver-risk intelligence and telematics platform for motor insurers and mobility businesses (India focus). Built from the Drive Intelligence project report (v2.0, December 2026).

## Architecture

- **Backend**: FastAPI (Python 3.11), PostgreSQL, SQLAlchemy 2.0, Alembic migrations, JWT auth, bcrypt password hashing.
- **Android**: Kotlin, Location + Sensor APIs, Room local DB, WorkManager-ready sync, foreground service for active trips.
- **Frontend**: React + TypeScript + Vite + Tailwind CSS, driver dashboard + insurer review view.
- **Deploy**: Docker Compose (Postgres + API).

## Modules (per report)

Auth & versioned consent, drivers/vehicles with time-bounded links, trip start/end, telemetry ingestion (idempotent batches), candidate event detection (hard braking, rapid acceleration, sharp cornering, speed-pattern anomalies), rule-based Live Driving Score (0–100) with confidence + explanations, insurer tenant-isolated read-only API, traffic-record import adapter (synthetic/authorised only), external evidence submission + human review + appeals, dispute workflow, API audit logs.

## Quick start

### Backend (Docker)

```bash
cd drive-intelligence
docker-compose up --build
```

API: `http://localhost:8000` | Docs: `http://localhost:8000/docs`

### Backend (local)

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
cp .env .env.local  # edit DATABASE_URL as needed
uvicorn app.main:app --reload
```

Run migrations:
```bash
alembic upgrade head
```

### Android

Open `android/` in Android Studio, sync Gradle, and run on an emulator or device. The app targets `http://10.0.2.2:8000` (emulator localhost).

### Frontend

```bash
cd frontend
npm install
npm run dev   # http://localhost:5173
```

## Key design principles (from report)

- Consent is versioned and purpose-specific (not a Boolean).
- Driver, vehicle, policyholder and account-holder identities are never collapsed into one field.
- Every event is a "candidate event" until validated; low data quality = low confidence, not poor driving.
- Score is a feedback indicator, not a crash probability or actuarial measure.
- Traffic records and external video remain isolated from adverse insurance decisions.
- Tenant isolation + object-level authorisation on every API endpoint.

## Status

Concept-stage prototype. Not an insurer, not an actuarial opinion, not legal advice. See the full project report for governance, legal release gates, and the recommended execution sequence.
