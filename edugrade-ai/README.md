# EduGrade AI

## 60-second demo

```bash
cd edugrade-ai
pip install -r requirements.txt && (cd frontend && npm install)
./start-dev.sh
```

Open http://localhost:5173, choose **Run demo evaluation**, and open the completed
results. The backend API is at http://localhost:8000/docs.

For an offline laptop, the launch script uses deterministic `hashing` embeddings and
`lexicon` sentiment by default. Set `EMBEDDING_BACKEND=sentence-transformers` and
`SENTIMENT_BACKEND=transformers` when the model files are already available locally.

The system accepts PDF/image uploads or pasted text, segments numbered questions,
grades against approved rubrics, analyzes sentiment separately, persists evaluations
to SQLite, and exports JSON, CSV, PDF, or HTML reports.

## Docker Compose (local development)

```bash
cp env.example .env
docker compose up --build
```

The Compose setup mounts backend, evaluation, training, data, and model files for
local development. The Vite `/api` proxy targets the backend container. Omit
`--build` on later starts unless dependencies or the Dockerfiles change.

To build and run only the backend image from the `edugrade-ai` directory:

```bash
docker build -f backend/Dockerfile -t edugrade-ai-backend .
docker run --rm -p 8000:8000 --env-file .env \
  -v "$PWD/data:/app/data" -v "$PWD/models:/app/models" \
  edugrade-ai-backend
```

The health endpoint is http://localhost:8000/api/health.

## Render backend and Vercel frontend

Connect this GitHub repository to Render and create a Docker web service with:

- Root directory: `edugrade-ai`
- Dockerfile path: `backend/Dockerfile`
- Health check path: `/api/health`
- Automatic deploys enabled for the desired Git branch

The image listens on Render's injected `PORT` (and defaults to port 8000 locally).
Set the following Render environment variables:

| Variable | Required | Value |
| --- | --- | --- |
| `CORS_ORIGINS` | Yes | Exact Vercel origin, e.g. `https://your-app.vercel.app`; comma-separate additional/custom origins |
| `DATA_DIR` | For persistent local files | `/var/data` when a Render disk is mounted at `/var/data` |
| `UPLOAD_DIR` | For persistent uploads | `/var/data/raw/uploads` with that disk |
| `MODELS_DIR` | For persistent trained models | `/var/data/models` with that disk |
| `DATABASE_URL` | For persistence | `sqlite:////var/data/edugrade.db` with that disk |
| `EMBEDDING_BACKEND` | Optional | `sentence-transformers` (default) or `hashing` |
| `EMBEDDING_MODEL` | Optional | Defaults to `sentence-transformers/all-MiniLM-L6-v2` |
| `SENTIMENT_BACKEND` | Optional | `transformers` (default) or `lexicon` |
| `SENTIMENT_MODEL` | Optional | Defaults to `cardiffnlp/twitter-roberta-base-sentiment-latest` |
| `OCR_ENGINE` | Optional | `auto` (default), `tesseract`, or `easyocr` |

Set `CORS_ORIGINS` to the exact deployed frontend origin; do not include a path or
trailing slash. A Render disk is required if SQLite data, uploads, or trained models
must survive deploys/restarts. SQLite on a disk is for a single backend instance;
the default container filesystem is ephemeral. Tesseract is installed in the image.

For Vercel, import the same repository with the project root set to
`edugrade-ai/frontend`, use `npm run build`, and set the output directory to `dist`.
Set `VITE_API_BASE_URL` to `https://<render-service>.onrender.com/api`. Leave it
unset for local Vite development, where `/api` continues through the existing proxy.
Redeploy the frontend after changing this build-time variable.

The current application has a development authentication bypass
(`AUTH_ENABLED=false` by default); its optional header checks are not a production
identity provider and the frontend does not send those identity headers. Do not expose
student data publicly until production authentication and authorization are provided.
The transformer models and PyTorch dependencies can also require substantial memory
and may download model files on first use; size the Render instance accordingly.
