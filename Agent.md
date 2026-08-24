# Hugging Face Space Deployment Guide & Agent Instructions

This codebase is configured for deployment to Hugging Face Spaces.

## 1. Deployment Configuration

### Target Space
- **Profile:** `Leon4gr45`
- **Space:** `powerbi`
- **Full Identifier:** `Leon4gr45/powerbi`
- **Frontend Port:** `7860` (mandatory for Hugging Face Spaces)

### Deployment Method
- **SDK:** `Docker` (configured via `Dockerfile` and `README.md` YAML frontmatter)

### HF Token & Authentication
- The environment variable `HF_TOKEN` (provided at execution time) is used for authenticating deployment, file management, and log streaming commands.
- Never hardcode credentials in code logic; read from environment where applicable.

### Key Deployment Files
- `Dockerfile`: Exposes port `7860` and sets `SUPERSET_PORT=7860`.
- `README.md`: Begins with Hugging Face YAML frontmatter:
  ```yaml
  ---
  title: Powerbi
  sdk: docker
  app_port: 7860
  ---
  ```
- `.hfignore`: Excludes build caches, `.git`, `node_modules`, and redundant files from upload.
- `Agent.md`: This reference file.

---

## 2. API Exposure and Documentation

### Mandatory Endpoints
- **`/health`**
  - **Method:** GET
  - **Purpose:** Health check endpoint returning HTTP 200 `OK`. Used by Hugging Face Space to monitor container status and transition state from *starting* -> *running*.
  - **Response:** `OK` (200)

- **`/api-docs`**
  - **Method:** GET
  - **Purpose:** Directs users/clients to full OpenAPI / Swagger documentation.
  - **URL:** `https://leon4gr45-powerbi.hf.space/api-docs`
  - **Response:** 302 Redirect to `/swagger/v1`

### Key Functional Endpoints

- **`/api/v1/chart/`**
  - **Method:** GET / POST
  - **Purpose:** Manage and query chart configurations and metadata.

- **`/api/v1/dashboard/`**
  - **Method:** GET / POST
  - **Purpose:** Manage and retrieve dashboard layouts, charts, and configurations.

- **`/api/v1/dataset/`**
  - **Method:** GET / POST
  - **Purpose:** Manage datasets and physical/virtual table sources.

- **`/api/v1/sqllab/`**
  - **Method:** POST
  - **Purpose:** Execute SQL queries via SQL Lab.

All REST endpoints are documented in detail via `/swagger/v1` (and reachable via `/api-docs`).

---

## 3. Deployment Workflow & Monitoring

### Standard Deployment Command
To deploy updates to the Hugging Face Space:

```bash
hf upload Leon4gr45/powerbi --repo-type=space
```

### Log Streaming & Monitoring
Monitor build and runtime logs to verify successful startup or diagnose failures:

```bash
# Build logs (SSE stream)
curl -N -H "Authorization: Bearer $HF_TOKEN" \
  "https://huggingface.co/api/spaces/Leon4gr45/powerbi/logs/build"

# Run logs (SSE stream once build completes)
curl -N -H "Authorization: Bearer $HF_TOKEN" \
  "https://huggingface.co/api/spaces/Leon4gr45/powerbi/logs/run"
```

If logs indicate any failure during build or startup, diagnose the error, apply necessary code changes, and upload again until the space is running smoothly.
