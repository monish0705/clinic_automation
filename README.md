# ClinicFlow

ClinicFlow handles clinic appointments over WhatsApp. Patients can check a doctor's availability, book a slot, reschedule, or cancel. A FastAPI service connects incoming messages to appointment records and reminder jobs.

## Follow a booking through the code

1. The [webhook routes](app/api/routes/webhooks.py) receive messages from the messaging provider.
2. The [appointment service](app/services/appointment_service.py) checks the patient, doctor, and requested slot. The [repository](app/repositories/appointment_repository.py) handles database access.
3. The [reminder worker](app/workers/reminder_worker.py) processes upcoming appointments.

## Run locally

Use Python 3.11 or later. From the repository root, create a virtual environment and install the dependencies. In PowerShell:

~~~powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
python scripts/init_db.py
python main.py
~~~

Open the [local API explorer](http://localhost:8000/docs) to inspect requests and responses. The initialization script creates tables and seeds demo records. For the container setup with PostgreSQL, see [Docker Compose](docker-compose.yml).

## Verify booking behavior

~~~shell
python -m pytest tests/test_appointment.py -v
python -m pytest -v
~~~

The [appointment tests](tests/test_appointment.py) exercise booking, rescheduling, cancellation, and patient ownership. The duplicate-slot test books a slot and then attempts a second booking. The [CI workflow](.github/workflows/ci.yml) runs pytest with SQLite. Concurrent transactions on PostgreSQL need a separate integration test.

## Technical reference

- [Architecture](docs/ARCHITECTURE.md) and [database design](docs/DATABASE_DESIGN.md)
- [API reference](docs/API_REFERENCE.md) and [language-model integration](docs/LLM_DESIGN.md)
- [Test documentation](docs/TESTING.md) and [CI runs](https://github.com/monish0705/clinic_automation/actions/workflows/ci.yml)
