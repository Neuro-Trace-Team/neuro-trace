# NeuroTrace

Pain is subjective and can be difficult to assess. EEG recordings may provide additional information about how a person perceives pain. NeuroTrace is a proof of concept for a system that processes EEG data and uses AI/ML methods to predict a person's pain level.

The project is based on a public EEG dataset containing laser-evoked potentials and the corresponding subjective pain ratings. It demonstrates the full workflow: EEG data ingestion and preprocessing, pain prediction, and presentation of results in a web application. The system is intended as a foundation for a deployable EEG-based pain assessment solution; its predictions are not a substitute for clinical assessment.

The current prediction target is the subjective pain rating associated with an individual laser stimulus, on a 0–10 scale. The project builds on the dataset described by [Zhao et al., *A comprehensive EEG dataset of laser-evoked potentials for pain research* (2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12405539/). Training data are obtained separately; they are not required to start the application with the supplied models.

## Features

- Doctor and administrator roles, token-based authentication, user management, and audit logs.
- Patient histories organized by pseudonymized IDs and examinations with EEG recordings and stimulus timestamps.
- Asynchronous signal processing, feature extraction, and event-level pain prediction.
- Examination progress, analysis results with optional confidence scores, and administrator diagnostics for system services.

Patient records use identifiers rather than names or contact details. The mapping between a patient ID and a person's identity is maintained outside NeuroTrace. Uploaded recordings and metadata must also be pseudonymized before submission.

## Services and architecture

The application consists of four services and supporting infrastructure, configured in [docker-compose.yml](docker-compose.yml).

| Service | Responsibility | Module |
| --- | --- | --- |
| `frontend` | React and TypeScript web application, styled with Tailwind CSS and served by Vite. Provides doctor and administrator workflows and proxies API requests to the backend. | [Source](services/frontend/) · [README](services/frontend/README.md) |
| `backend` | FastAPI API for authentication, users, patients, examinations, audit logs, and diagnostics. Stores uploads in RustFS, starts preprocessing, and exposes ML results to the frontend. | [Source](services/backend/) · [README](services/backend/README.md) |
| `preprocessing` | FastAPI service and MNE-based EEG pipeline. Reads EDF/BDF recordings, selects 19 EEG channels, filters and resamples signals, extracts event-based spectral, entropy, connectivity, microstate, and graph features, and publishes them to RabbitMQ. Saves feature tables and quality reports to RustFS. | [Source](services/preprocessing/) · [README](services/preprocessing/README.md) |
| `ml` | FastAPI service and RabbitMQ consumer. Runs the supplied LightGBM model, optionally estimates confidence using conformalized quantile regression (CQR), persists analyses, and publishes examination completion events. | [Source](services/ml/) · [README](services/ml/README.md) |
| `rabbitmq` | Durable queues for features awaiting analysis and notifications about completed examinations. | [Queue message schema](contracts/preprocessing-to-ml/combained_features.v2.schema.json) |
| `rustfs` | S3-compatible object storage for original recordings, stimulus timestamps, extracted features, and preprocessing reports. | [Storage integration](services/backend/README.md#rustfs-usage) |
| `auth-db`, `medical-db`, `audit-db`, `model-db` | Four PostgreSQL databases separating accounts and sessions, patient/examination metadata, audit events, and ML analyses. | [SQL initialization and migrations](database/) |

```mermaid
flowchart LR
    UI[Web frontend] --> API[Backend API]
    API --> S3[(RustFS: EEG and timestamps)]
    API --> PRE[Preprocessing]
    S3 --> PRE
    PRE --> FEATURES[RabbitMQ: features]
    FEATURES --> ML[ML service]
    ML --> DB[(Model database)]
    ML --> DONE[RabbitMQ: completion]
    DONE --> API
    API -->|Read analyses| ML
```

An upload creates an examination in `PREPROCESSING` state. The backend stores the recording and a companion `timestamps.json`, then passes their storage coordinates to preprocessing. Features are sent as individual event messages to ML. Once all analyses are saved, a completion event changes the examination to `READY`. Results are retrieved through the backend; the frontend does not connect directly to databases or processing services.

## Run with Docker Compose

### Requirements

- Git with Git LFS, which stores the trained `.joblib` models.
- Docker Engine or Docker Desktop with Docker Compose v2.
- Available host ports: `3000`, `8080`, `5432`–`5435`, `5672`, `15672`, `9000`, and `9001`.
- Internet access for the initial download of model artifacts, container images, and dependencies.

Python and Node.js are provided by the container images; host installations are only needed for development outside Docker.

### Prepare and start

Run the following commands from the repository root:

```bash
git lfs install
git lfs pull
cp .env.example .env
```

If `.env` already exists, keep it and compare its settings with [.env.example](.env.example). Configure `JWT_SECRET` (at least 32 characters), the RustFS access keys, and RabbitMQ credentials. Keep the queue names consistent across services. With the default empty `RABBITMQ_EXCHANGE`, `RABBITMQ_ROUTING_KEY` must equal `PENDING_ANALYSIS_QUEUE_NAME`, as in the example file.

The model files under [services/ml/models](services/ml/models/) must contain the actual Git LFS artifacts. ML refuses to start with missing models or LFS pointer files. Compose selects the point model through `MODEL_PATH` and the CQR artifacts through `CQR_BASE_PATH`.

```bash
docker compose up --build -d
docker compose ps
```

The first build downloads dependencies and may take several minutes. Wait for services with health checks to become healthy before signing in. The supplied Compose configuration is intended for local development and exposes database and infrastructure ports on the host.

### Create the first administrator

On a fresh database, create an account using the backend bootstrap command:

```bash
docker compose exec backend python -m src.scripts.bootstrap_admin \
  --email admin@example.com \
  --first-name Local \
  --last-name Administrator
```

The command prompts for a password of at least 12 characters. It runs only when the authentication database contains no users. Sign in with this account and use the administrator interface to create further accounts, including a doctor account for uploading examinations.

### Local addresses

| Component | Address |
| --- | --- |
| Web application | [http://localhost:3000](http://localhost:3000) |
| Backend API / OpenAPI documentation | [http://localhost:8080](http://localhost:8080) / [Swagger UI](http://localhost:8080/docs) |
| Backend readiness | [http://localhost:8080/health/ready](http://localhost:8080/health/ready) |
| RabbitMQ management UI | [http://localhost:15672](http://localhost:15672) |
| RustFS console / S3 API | [http://localhost:9001](http://localhost:9001) / [http://localhost:9000](http://localhost:9000) |
| PostgreSQL: auth / medical / audit / model | `localhost:5432` / `5433` / `5434` / `5435` |

RabbitMQ and RustFS use the credentials configured in `.env`. Preprocessing (`preprocessing:8001`) and ML (`ml:8000`) are available inside the Compose network; their ports are not published to the host.

### Logs, shutdown, and persistent data

```bash
docker compose logs -f backend preprocessing ml
docker compose down
```

Database, RabbitMQ, and RustFS data remain in Docker volumes after shutdown. Preprocessing's local job history is stored in the container filesystem and is not backed by a volume in the supplied Compose file; exported CSVs and reports remain in RustFS.

SQL initialization scripts run only for empty database volumes. When updating an existing installation, review and apply the relevant scripts under [database/](database/) and the migration notes in the module READMEs. `docker compose down -v` deletes the stack's volumes, including stored examinations and accounts; use it only for an intentional reset of local data.

## Use the application

1. Sign in as a doctor and select a patient ID or create a new pseudonymized patient record.
2. Create an examination by uploading an EDF/BDF recording and entering stimulus timestamps in `HH:MM:SS:mmm` format, measured from the beginning of the recording.
3. Follow preprocessing and analysis progress, then open a completed examination to review event-level predictions and available confidence scores.
4. Use the patient history to return to earlier examinations. Administrators can manage accounts, inspect audit logs, and check service status.

The recording must contain the channels required by the preprocessing pipeline; missing channels are not interpolated. Signal quality and feature availability affect analysis validity. For the shipped regressor, confidence is a relative score derived from prediction interval width, not a probability that the result is correct. See the [preprocessing limitations](services/preprocessing/README.md#limitations) and [ML confidence description](services/ml/README.md#confidence).

## Development and documentation

Each service has its own dependencies, Dockerfile, and tests. Follow its README when running it independently.

- [Backend API and database contracts](services/backend/README.md)
- [Frontend configuration and tests](services/frontend/README.md)
- [EEG preprocessing, input formats, features, and quality controls](services/preprocessing/README.md)
- [Preprocessing visualizations](services/preprocessing/README.visualizations.md)
- [ML models, configuration, messaging, and tests](services/ml/README.md)
- [Preprocessing integration tests](services/preprocessing/tests/integration/README.md)
- [Full EEG end-to-end test](tests/e2e_e01/README.md) and [acceptance test plan](PLAN_TESTOW_E2E_EEG.md) — require a separately available reference recording and a configured fixture manifest.
- [Project report](report_base.md)
- [Continuous integration workflow](.github/workflows/ci.yml)

The first run may take a few minutes while Docker downloads images and builds the application. Open the web app at [http://localhost:3000](http://localhost:3000). The API is available at [http://localhost:8080](http://localhost:8080).

- Filip Andrasz
- Dominik Gabiś
- Marek Gagaczowski
- Kacper Mocek

## Third-party licenses and acknowledgements

NeuroTrace uses the third-party components listed below. License information is based on the dependency manifests, frontend lockfile, installed Python package metadata, and linked upstream sources. Copyright belongs to each component's authors. This repository currently has no top-level `LICENSE` file; the licenses below describe dependencies and do not assign a license to NeuroTrace itself.

### Application libraries

| Components | License | Upstream license / reference |
| --- | --- | --- |
| React, React DOM, React Router, Axios, Tailwind CSS, Vite, vite-plugin-svgr | MIT | License metadata in [package-lock.json](services/frontend/package-lock.json) and the `LICENSE` files shipped with each npm package |
| FastAPI, SQLAlchemy, Alembic, Pydantic, pydantic-settings, argon2-cffi, PyJWT | MIT | Package metadata; [FastAPI license](https://github.com/fastapi/fastapi/blob/master/LICENSE) |
| LightGBM, ONNX Runtime | MIT | [LightGBM](https://github.com/lightgbm-org/LightGBM/blob/main/LICENSE), [ONNX Runtime](https://github.com/microsoft/onnxruntime/blob/main/LICENSE) |
| Uvicorn, Starlette, HTTPX | BSD-3-Clause | Package metadata and the license files included in their distributions |
| NumPy, pandas, SciPy, scikit-learn, NetworkX, joblib | BSD-3-Clause for the main projects; bundled code may carry additional licenses | Package license files, including bundled-library notices; [SciPy license](https://github.com/scipy/scipy/blob/main/LICENSE.txt) |
| MNE-Python, mne-connectivity, mne-icalabel | BSD-3-Clause | Package license files; [mne-icalabel license](https://github.com/mne-tools/mne-icalabel/blob/main/LICENSE) |
| boto3, botocore, aio-pika, aiormq, asyncpg, python-multipart | Apache-2.0 | Package metadata; [asyncpg license](https://github.com/MagicStack/asyncpg/blob/master/LICENSE) |
| psycopg and psycopg-binary | LGPL-3.0-only | [Psycopg license declaration](https://github.com/psycopg/psycopg/blob/master/psycopg/pyproject.toml), [license text](https://github.com/psycopg/psycopg/blob/master/LICENSE.txt) |
| Matplotlib | Matplotlib license (PSF-based) | [Matplotlib license agreement](https://github.com/matplotlib/matplotlib/blob/main/LICENSE/LICENSE) |
| certifi (transitive dependency) | MPL-2.0 | [Certifi license](https://github.com/certifi/python-certifi/blob/master/LICENSE) |
| python-dateutil (transitive dependency) | Apache-2.0 OR BSD-3-Clause | [python-dateutil license](https://github.com/dateutil/dateutil/blob/master/LICENSE) |

The Python dependency sources are the [backend pyproject.toml](services/backend/pyproject.toml), [preprocessing requirements](services/preprocessing/requirements.txt), and [ML requirements](services/ml/requirements.txt). They include transitive dependencies and, in some cases, version ranges; the complete notices must match the versions actually installed in a distributed build.

### Frontend tooling and transitive dependencies

The [frontend lockfile](services/frontend/package-lock.json) also records these licenses, including development and test dependencies:

| License | Examples present in the lockfile |
| --- | --- |
| MIT | ESLint, Vitest, Testing Library, jsdom, axios-mock-adapter, React type definitions |
| Apache-2.0 | TypeScript, selected ESLint utilities, aria-query |
| BSD-2-Clause | entities, eslint-scope, espree, estraverse, webidl-conversions |
| BSD-3-Clause | esquery, source-map-js, tough-cookie |
| ISC | semver, picocolors, saxes, which |
| 0BSD | tslib |
| MIT-0 | @csstools/color-helpers, @csstools/css-syntax-patches-for-csstree |
| BlueOak-1.0.0 | minimatch, the lru-cache copy used by jsdom |
| MPL-2.0 | [Lightning CSS](https://github.com/parcel-bundler/lightningcss/blob/master/LICENSE), including its platform packages |
| Python-2.0 | argparse |
| CC-BY-4.0 | caniuse-lite compatibility data |
| CC0-1.0 | mdn-data |

Python development and end-to-end tooling also includes pytest and Ruff (MIT), Playwright (Apache-2.0), and testcontainers-python (Apache-2.0); see the backend development dependencies, [ML development requirements](services/ml/requirements-dev.txt), and [end-to-end requirements](tests/e2e_e01/requirements.txt).

### Infrastructure and fonts

| Component | License | Source |
| --- | --- | --- |
| PostgreSQL | PostgreSQL License | [License and copyright notices](https://www.postgresql.org/about/licence/) |
| RabbitMQ server and core plugins | MPL-2.0; selected files use Apache-2.0 | [RabbitMQ licensing](https://github.com/rabbitmq/rabbitmq-server/blob/main/LICENSE) |
| RustFS 1.0.3 | Apache-2.0 | [License for the configured release](https://github.com/rustfs/rustfs/blob/1.0.3/LICENSE) |
| Inter font | SIL Open Font License 1.1 | [Inter license and authors](https://github.com/google/fonts/blob/main/ofl/inter/OFL.txt) |
| Baloo 2 font | SIL Open Font License 1.1 | [Baloo 2 license and authors](https://github.com/google/fonts/blob/main/ofl/baloo2/OFL.txt) |

Inter and Baloo 2 are requested from Google Fonts in the frontend stylesheet. Container base images (Python, Node.js, Debian, Alpine) and their operating-system packages carry their own license notices as well.

When redistributing dependencies, retain their applicable license texts, copyright notices, disclaimers, and any required `NOTICE` files. Apache-2.0 also requires identifying modifications; MPL and LGPL components have source-availability requirements under their respective distribution terms. Preserve the relevant font notices when bundling fonts and attribution for CC-BY-4.0 data. This overview is an inventory, not a replacement for the complete notices shipped with each package or container image. Dataset and trained-model redistribution terms must be considered separately from library licenses.
