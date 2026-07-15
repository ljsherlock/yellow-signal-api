# yellow-signal-api

Flask API for Yellow Signal. GCP project: `yellow-signal-prod`. Firestore database: `yellow-signal`.

## Local development

Requires Python 3.12.

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Set emulator env vars before starting:

```bash
export FIRESTORE_EMULATOR_HOST="localhost:8090"
export FIREBASE_AUTH_EMULATOR_HOST="localhost:9099"
```

Start the Firebase emulator (first time: `firebase init emulators`, select Auth + Firestore):

```bash
firebase emulators:start
```

Start the API:

```bash
flask run --port 8080
```

Create `.env.development` (not committed):

```
APOLLO_API_KEY=...
PDL_API_KEY=...
ROCKETREACH_API_KEY=...
ZEROBOUNCE_API_KEY=...
HUNTER_API_KEY=...
OPENAI_API_KEY=...
GEMINI_API_KEY=...
FIREBASE_DB=yellow-signal
AGENT_WORKER_URL=http://localhost:8081
AGENT_FIREBASE_DB=yellow-signal
ENV=development
```

## CI/CD

- **PR**: Cloud Build builds the Docker image. Must pass before merge.
- **Merge to main**: Cloud Build builds → pushes to Artifact Registry → deploys to Cloud Run (`yellow-signal-api`, `us-central1`).

Triggered automatically via Cloud Build. No manual `gcloud` commands needed.
