# WhatsApp PDF Chatbot — n8n Community Edition (Google Gemini + Qdrant)

A self-contained Docker stack plus two portable **n8n Community Edition** workflows for a WhatsApp chatbot that answers questions **strictly from your uploaded PDF documents**. Retrieval-augmented generation (RAG) is handled by **Google Gemini** (`gemini-2.5-flash` for chat, `gemini-embedding-001` for embeddings), **Qdrant** as the vector database, and the **official WhatsApp Business Cloud API** for messaging.

Everything runs locally with Docker Compose. An optional **Cloudflare Tunnel** profile exposes n8n over public HTTPS so Meta can deliver WhatsApp webhooks without a server or domain. No custom community nodes are required.

## Contents

- [What you get](#what-you-get)
- [How it works](#how-it-works)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Environment variables](#environment-variables)
- [Workflow reference](#workflow-reference)
- [Verification and smoke tests](#verification-and-smoke-tests)
- [Useful Qdrant commands](#useful-qdrant-commands)
- [Day-2 operations](#day-2-operations)
- [Troubleshooting](#troubleshooting)
- [Security and production checklist](#security-and-production-checklist)
- [Hosting on another n8n instance](#hosting-on-another-n8n-instance)
- [Known limitations](#known-limitations)

---

## What you get

| Capability | Where it lives |
| --- | --- |
| One-command local stack (PostgreSQL, Qdrant, n8n) | `docker-compose.yml` |
| Automatic creation of the `pdf_knowledge_base` collection (`3072` dims, Cosine) | `qdrant-init` service |
| PDF upload web form → parse → chunk → embed → upsert | `workflows/01-pdf-ingestion-qdrant.json` |
| WhatsApp text messages answered from PDFs, with per-user memory | `workflows/02-whatsapp-pdf-chatbot.json` |
| Local chat UI for testing without WhatsApp | **When chat message received** trigger in workflow 02 |
| Optional public HTTPS webhook for Meta | `cloudflared` service (`--profile tunnel`) |

## How it works

```mermaid
flowchart LR
  subgraph ING["Workflow 01 - PDF ingestion"]
    A["Upload PDF Form"] --> B["Normalize PDF Files"] --> C["Default Data Loader"] --> D["Splitter 1000/200"] --> E["Gemini embeddings"] --> F[("Qdrant pdf_knowledge_base")]
  end
  subgraph CHAT["Workflow 02 - WhatsApp PDF chatbot"]
    U["WhatsApp user"] -->|text| W["WhatsApp Trigger"] --> T["Only text messages"] --> N["Normalize WhatsApp input"] --> G["AI Agent (Gemini 2.5 Flash)"]
    L["Local chat UI"] --> CT["When chat message received"] --> NT["Normalize chat input"] --> G
    F -. "top-5 similarity search" .-> G
    G --> R{"WhatsApp?"}
    R -->|yes| S["WhatsApp Business Cloud"] --> U
    R -->|no| UI["Chat reply"]
  end
```

**Ingestion (workflow 01):** a PDF is uploaded through the n8n form trigger, flattened into one item per file, parsed with the PDF loader, split into `1000`-character chunks with `200`-character overlap, embedded with `models/gemini-embedding-001` (3072 dimensions), and upserted into Qdrant with `source` (filename) and `uploaded_at` metadata.

**Retrieval + answer (workflow 02):** an incoming message is filtered to text, normalized into `chatInput`/`sessionId`/`recipientPhone`, and handed to an AI Agent. The agent can call the Qdrant `pdf_knowledge_base` tool (`topK: 5`), which embeds the question with the same Gemini embedding model and returns the closest chunks. Gemini 2.5 Flash then answers using only that context. Replies are routed back to WhatsApp, or to the chat UI when testing locally.

**Agent settings:** `temperature: 0.2`, `topK: 5`, buffer-window memory of `10` messages, memory keyed per WhatsApp sender (`<wa_id>_wa`) or per chat session (`<sessionId>_chat`). The system prompt instructs the agent to cite the source PDF filename and to say when information is not present in the documents.

## Repository structure

```text
.
├── docker-compose.yml                     # PostgreSQL 16 + Qdrant + qdrant-init + n8n (+ optional cloudflared)
├── .env                                   # Local values (gitignored)
├── .env.example                           # Template for new environments
├── .gitignore                             # Ignores .env, data dirs and uploaded PDFs
├── README.md
├── pdfs/                                  # Optional local folder mounted at /data/pdfs (unused by default)
│   └── .gitkeep
└── workflows/
    ├── 01-pdf-ingestion-qdrant.json       # Upload PDFs -> chunks -> Gemini embeddings -> Qdrant
    └── 02-whatsapp-pdf-chatbot.json       # WhatsApp / chat trigger -> agent -> Qdrant retrieval -> reply
```

## Prerequisites

- **Docker Desktop** (Windows/macOS) or Docker Engine + Compose v2 (Linux). On Windows, WSL 2 backend is recommended.
- **~4 GB of free RAM** for PostgreSQL + Qdrant + n8n comfortable operation.
- **Ports `5678`, `6333`, `6334` free** on the host (configurable in `.env`).
- A **Google AI Studio / Gemini API key** — create one at <https://aistudio.google.com/app/apikey>.
- *(Optional, for WhatsApp)* A **Meta Developer app** with the WhatsApp product added and a test or production phone number.
- *(Optional, for public webhooks)* Outbound internet access for the Cloudflare quick tunnel.

## Quick start

### 1. Configure the environment

A working `.env` is included for local development. To start clean, or when cloning elsewhere:

```powershell
Copy-Item .env.example .env
```

Then review the values, especially `N8N_ENCRYPTION_KEY` and `POSTGRES_PASSWORD` before exposing the stack to anyone.

### 2. Start the stack

```powershell
docker compose up -d
```

Verify:

- **n8n UI:** <http://localhost:5678> — complete the local owner account setup on first run.
- **Qdrant dashboard:** <http://localhost:6333/dashboard> — confirm the `pdf_knowledge_base` collection exists with `3072` dimensions and `Cosine` distance.
- **Init log:** `docker compose logs qdrant-init` should report either `Creating Qdrant collection ...` or `already exists`.

### 3. Import the workflows

In n8n, go to **Workflows → Import from File** and import both files:

- `workflows/01-pdf-ingestion-qdrant.json`
- `workflows/02-whatsapp-pdf-chatbot.json`

Or import from inside the container:

```powershell
docker exec -u node n8n-community n8n import:workflow --input=/workflows/01-pdf-ingestion-qdrant.json
docker exec -u node n8n-community n8n import:workflow --input=/workflows/02-whatsapp-pdf-chatbot.json
```

> The JSON files contain placeholder credential IDs (`GEMINI_CREDENTIAL_ID`, `QDRANT_CREDENTIAL_ID`, `WHATSAPP_TRIGGER_CREDENTIAL_ID`, `WHATSAPP_API_CREDENTIAL_ID`). After import, some nodes show a red "Credential not found" warning until you re-select real credentials — this is expected.

### 4. Configure credentials

Create the credentials under **Credentials → Add Credential**, then open each listed node and select the credential.

| Credential | Type | Field values | Attach to |
| --- | --- | --- | --- |
| Google Gemini API | `googlePalmApi` (Google Gemini / PaLM API) | API key from Google AI Studio | `Embeddings Google Gemini` in **both** workflows, and `Google Gemini Chat Model` in workflow 02 |
| Qdrant Local / Cloud | `qdrantApi` | URL `http://qdrant:6333`; API key empty locally (or your Qdrant Cloud key) | `Qdrant Vector Store (Insert)` in workflow 01, `Qdrant Vector Store` in workflow 02 |
| WhatsApp OAuth / Trigger | `whatsAppTriggerApi` | App/Client ID, app secret, and a webhook verify token you choose (labels vary slightly by n8n version) | `WhatsApp Trigger` in workflow 02 |
| WhatsApp Business Cloud | `whatsAppApi` | Access token, business account ID | `WhatsApp Business Cloud` in workflow 02 |

For **WhatsApp Business Cloud**, also open the node and set **Phone Number ID** — it is intentionally left blank in the exported workflow.

### 5. Ingest PDFs

1. Open **01 - PDF Ingestion to Qdrant (Gemini)**.
2. Open the **Upload PDF Form** node and use its **Test URL** while editing, or **Activate** the workflow and use the **Production URL** (default: `http://localhost:5678/form/upload-pdf-knowledge-base`).
3. Upload one or more `.pdf` files (the field accepts multiple files and requires at least one).
4. Each file is chunked (`1000` chars / `200` overlap) and indexed into `pdf_knowledge_base`. The final **Ingestion Summary** node returns `status: indexed` and the collection name.

> Workflow 01 does not need to stay active for chatbot retrieval. Activate it only if you want the form permanently available.

### 6. Test locally (no WhatsApp required)

1. Open **02 - WhatsApp PDF Chatbot (Gemini + Qdrant)**.
2. Click **Open chat** for the **When chat message received** trigger (bottom of the canvas), or execute the workflow to reveal the test chat.
3. Ask questions about your PDFs. Verify the answers, citations, and that unrelated questions are politely declined.
4. Check **Executions** to inspect retrieved chunks and confirm the agent called the `pdf_knowledge_base` tool.

### 7. Connect Meta WhatsApp Cloud API (optional)

Meta requires a public **HTTPS** callback URL.

1. Start the stack with the tunnel profile:
   ```powershell
   docker compose --profile tunnel up -d
   docker logs -f n8n-cloudflared
   ```
2. Copy the printed `https://<random>.trycloudflare.com` URL and set it as `WEBHOOK_URL` in `.env` — **with a trailing slash**, e.g. `https://<random>.trycloudflare.com/`.
3. Recreate n8n so it picks up the new public URL:
   ```powershell
   docker compose up -d n8n
   ```
4. Open workflow 02 and **Activate** it.
5. In the **WhatsApp Trigger** node, copy the **Production Webhook URL** and use it as the **Callback URL** in Meta (**WhatsApp → Configuration → Webhook**). Enter the same verify token you configured in the n8n credential, then subscribe to the **`messages`** field.
6. In Meta **WhatsApp → API Setup**, add your personal WhatsApp number as a test recipient, then send a text message to the business test number.

> Quick tunnels (`trycloudflare.com`) generate a **new URL every time the container restarts**. Whenever that happens, update `WEBHOOK_URL`, recreate n8n, and update the callback URL in Meta. For anything beyond a demo, use a named Cloudflare Tunnel or a real HTTPS reverse proxy.

> Meta's **temporary access token expires after 24 hours**. For ongoing use, create a System User with a permanent token and put it in the `whatsAppApi` credential.

## Environment variables

Defined in `.env` / `.env.example` and consumed by `docker-compose.yml`.

| Variable | Default | Used by | Notes |
| --- | --- | --- | --- |
| `POSTGRES_USER` | `n8n` | postgres, n8n | n8n's internal database user |
| `POSTGRES_PASSWORD` | `n8n_local_dev_password` | postgres, n8n | Change before hosting. Changing it after first boot requires updating the DB user/volume. |
| `POSTGRES_DB` | `n8n` | postgres, n8n | Database name |
| `N8N_PORT` | `5678` | n8n | Host port for the n8n UI/webhooks |
| `N8N_HOST` | `localhost` | n8n | Hostname n8n advertises |
| `N8N_PROTOCOL` | `http` | n8n | Use `https` when behind a TLS reverse proxy |
| `WEBHOOK_URL` | `http://localhost:5678/` | n8n | Public base URL; **must end with `/`**. Set to your tunnel/domain for WhatsApp. |
| `N8N_ENCRYPTION_KEY` | `dev-only-...` | n8n | Encrypts stored credentials. Generate a unique 32+ char key and never change it after creating credentials. |
| `GENERIC_TIMEZONE` | `UTC` | n8n | Used by schedules/timestamps |
| `QDRANT_PORT` | `6333` | qdrant | Host REST port (dashboard/API) |
| `QDRANT_GRPC_PORT` | `6334` | qdrant | Host gRPC port |
| `QDRANT_COLLECTION` | `pdf_knowledge_base` | qdrant-init | Collection created on first start. The workflows hardcode `pdf_knowledge_base`; if you rename it here, update both Qdrant nodes. |
| `QDRANT__SERVICE__API_KEY` | *(unset)* | — | Present as a comment in `.env.example` but **not applied by this compose file**. If you need Qdrant auth, front Qdrant with it and put the same key in the n8n Qdrant credential. |

Optional tuning not set by the compose file: add `N8N_PAYLOAD_SIZE_MAX` (bytes, default `16` MB) to the n8n service environment if you need to upload very large PDFs.

## Workflow reference

### Workflow 01 — `01 - PDF Ingestion to Qdrant (Gemini)`

| Node | Type | Purpose |
| --- | --- | --- |
| `Upload PDF Form` | Form Trigger | Serves the upload form; accepts multiple `.pdf` files in field `pdf_files` |
| `Normalize PDF Files` | Code | Turns each uploaded binary into its own item; renames the binary key to `data`; records `fileName`, `mimeType`, `uploadedAt` |
| `Default Data Loader` | Document Loader | Loads the PDF binary with the `pdfLoader`; adds `source` and `uploaded_at` metadata |
| `Recursive Character Text Splitter` | Text Splitter | `chunkSize: 1000`, `chunkOverlap: 200` |
| `Embeddings Google Gemini` | Embeddings | `models/gemini-embedding-001` (3072 dims) |
| `Qdrant Vector Store (Insert)` | Vector Store | Upserts chunks into `pdf_knowledge_base` |
| `Ingestion Summary` | Set | Returns `status: indexed` and `collection: pdf_knowledge_base` |

### Workflow 02 — `02 - WhatsApp PDF Chatbot (Gemini + Qdrant)`

| Node | Type | Purpose |
| --- | --- | --- |
| `WhatsApp Trigger` | WhatsApp Trigger | Receives Meta webhook updates for the `messages` field |
| `Only Text Messages` | Filter | Drops non-text messages (images, audio, documents, etc.) |
| `Normalize WhatsApp Input` | Set | Builds `chatInput`, `sessionId` (`<wa_id>_wa`), `recipientPhone`, `channel: whatsapp` |
| `When chat message received` | Chat Trigger | Local chat UI for testing without WhatsApp |
| `Normalize Test Chat Input` | Set | Builds `chatInput`, `sessionId` (`<sessionId>_chat`), `channel: chat` |
| `AI Agent` | AI Agent | Answers from the `pdf_knowledge_base` tool using the system prompt |
| `Google Gemini Chat Model` | Chat Model | `models/gemini-2.5-flash`, `temperature: 0.2` |
| `Simple Memory` | Buffer Window Memory | `contextWindowLength: 10`, keyed by `sessionId` |
| `Qdrant Vector Store` | Vector Store Tool | `retrieve-as-tool`, tool name `pdf_knowledge_base`, `topK: 5` |
| `Embeddings Google Gemini` | Embeddings | `models/gemini-embedding-001` (must match workflow 01) |
| `Is WhatsApp Channel?` | IF | Routes to WhatsApp when the WhatsApp trigger executed, otherwise to the chat reply |
| `WhatsApp Business Cloud` | WhatsApp | Sends the agent's `output` as a text message |
| `Test Chat Reply` | Set | Returns `output` to the chat UI |

## Verification and smoke tests

```powershell
# Containers are running and healthy
docker compose ps

# Qdrant collection exists (look for "size": 3072, "distance": "Cosine" and points_count > 0)
curl.exe -s http://localhost:6333/collections/pdf_knowledge_base

# Init service output
docker compose logs qdrant-init

# n8n and tunnel logs
docker compose logs --tail=100 n8n
docker compose logs --tail=100 cloudflared
```

In n8n, run workflow 01 once and confirm the execution ends at **Ingestion Summary**. Then run workflow 02 from the chat UI and confirm in **Executions** that the Qdrant tool returned chunks and the final node produced a reply.

## Useful Qdrant commands

```powershell
# Point count for the collection
(Invoke-RestMethod "http://localhost:6333/collections/pdf_knowledge_base").result.points_count

# Delete a single document's chunks by filename metadata
$body = @{
  filter = @{ must = @(@{ key = "metadata.source"; match = @{ value = "your-file.pdf" } }) }
} | ConvertTo-Json -Depth 6
Invoke-RestMethod -Method Post `
  -Uri "http://localhost:6333/collections/pdf_knowledge_base/points/delete" `
  -ContentType "application/json" -Body $body

# Drop and recreate the collection (also wipes all indexed PDFs)
curl.exe -X DELETE http://localhost:6333/collections/pdf_knowledge_base
docker compose run --rm qdrant-init
```

## Day-2 operations

```powershell
# Follow logs
docker compose logs -f n8n
docker compose logs -f qdrant

# Restart one service (e.g. after changing WEBHOOK_URL)
docker compose up -d n8n

# Stop the stack (data preserved in named volumes)
docker compose down

# Stop only the tunnel
docker compose --profile tunnel stop cloudflared

# Update images
docker compose pull
docker compose up -d

# Back up n8n's database
cmd /c "docker exec n8n-postgres pg_dump -U n8n -Fc n8n > n8n-backup.dump"

# Restore from backup
cmd /c "docker exec -i n8n-postgres pg_restore -U n8n -d n8n --clean --if-exists < n8n-backup.dump"
```

Also export both workflows from the n8n UI as JSON so they can be re-imported independently of the database backup.

> **Destructive:** `docker compose down -v` deletes the `postgres_data`, `qdrant_data`, and `n8n_data` volumes — all workflows, credentials, executions, and vectors.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Nodes show "Credential not found" after import | Placeholder credential IDs in the JSON | Open each node and re-select the real credential |
| Form URL returns `404` / "not found" | Workflow inactive or different path | Use the node's **Test URL**, or activate the workflow and use the production URL |
| Ingestion fails with "collection not found" | `qdrant-init` did not run, or `QDRANT_COLLECTION` was renamed | `docker compose logs qdrant-init`; run `docker compose run --rm qdrant-init`; if renamed, update both Qdrant nodes |
| Qdrant error about vector dimension | Collection size ≠ 3072 or embeddings changed | Delete the collection, rerun `qdrant-init`, and keep `gemini-embedding-001` in both workflows |
| Gemini `400` / `401` / `403` / quota errors | Wrong key, wrong credential type, or exhausted quota | Use a Google AI Studio key with the `googlePalmApi` credential; verify the key's project has the Generative Language API enabled and quota available |
| Large PDF upload fails | n8n payload limit (default ~16 MB) | Add `N8N_PAYLOAD_SIZE_MAX` (e.g. `67108864`) to the n8n environment and recreate the container |
| WhatsApp webhook verification fails | n8n not public/HTTPS, workflow inactive, or verify token mismatch | Start the tunnel, set `WEBHOOK_URL` with a trailing slash, recreate n8n, activate workflow 02, and match the verify token in Meta |
| WhatsApp messages never reach n8n | Not subscribed to `messages`, stale callback URL, or tunnel URL changed | Re-check Meta webhook config; after a tunnel restart, update both `WEBHOOK_URL` and the callback URL |
| WhatsApp send fails with `131047` / re-engagement error | Reply sent outside the 24-hour customer service window | Reply within 24 hours of the user's last message, or send an approved message template |
| WhatsApp send fails: recipient not allowed | Test number only messages approved recipients | Add the recipient under Meta **API Setup** |
| Chatbot says it cannot find information | No PDFs indexed, empty collection, or question needs broader context | Check `points_count`, re-upload PDFs, raise `topK`, and ask more specific questions |
| Answers ignore the PDFs | Agent not calling the tool or system prompt altered | Keep system prompt rule 1 ("always query `pdf_knowledge_base`"); keep temperature low |
| Duplicate replies | Both the chat trigger and WhatsApp trigger produced a run | Test through one channel at a time and inspect **Executions** |
| n8n restarts in a loop after editing `.env` | PostgreSQL password changed but the volume still has the old one | Restore the previous `POSTGRES_PASSWORD`, or reset the volume (destructive) and recreate the DB |
| Port already in use | Another service on `5678`/`6333`/`6334` | Change `N8N_PORT` / `QDRANT_PORT` / `QDRANT_GRPC_PORT` in `.env` and recreate |
| Scanned PDFs produce no text | The PDF loader extracts embedded text only | Run OCR on the PDF before uploading |

## Security and production checklist

- [ ] Change `POSTGRES_PASSWORD` from the development default.
- [ ] Generate a unique `N8N_ENCRYPTION_KEY` and keep it stable — changing it makes stored credentials unreadable:
  ```powershell
  -join ((1..64) | ForEach-Object { '{0:x}' -f (Get-Random -Maximum 16) })
  ```
- [ ] Set `WEBHOOK_URL` to a public **HTTPS** URL and terminate TLS with a reverse proxy (Caddy, Traefik, Nginx) or a named Cloudflare Tunnel.
- [ ] Do **not** publish Qdrant ports (`6333`, `6334`) to the internet; bind them to `127.0.0.1` or remove the port mappings when co-locating everything in Docker.
- [ ] If Qdrant is remote or shared, enable Qdrant auth and put the API key in the n8n Qdrant credential.
- [ ] Keep `.env` out of version control — `.gitignore` already excludes it.
- [ ] Use a permanent Meta system-user access token instead of the 24-hour temporary token.
- [ ] Restrict and monitor the Gemini API key; enable quotas/billing alerts.
- [ ] Keep images updated (`docker compose pull`) and review breaking changes before major bumps.
- [ ] Remember there is **one shared knowledge base**: anyone who can message the bot can retrieve content from every indexed PDF.

## Hosting on another n8n instance

Both workflows use **only built-in n8n Community Edition nodes** — no community packages are needed.

1. Import `workflows/01-pdf-ingestion-qdrant.json` and `workflows/02-whatsapp-pdf-chatbot.json` into your hosted n8n instance.
2. Provide a reachable **Qdrant** instance (self-hosted Docker or Qdrant Cloud free tier) with a collection named `pdf_knowledge_base`, size **`3072`**, distance **`Cosine`**. For Qdrant Cloud, use the cluster URL and API key in the `qdrantApi` credential.
3. Recreate the four credentials on the target instance and re-select them in every node that references one.
4. Set `WEBHOOK_URL` to your hosted **HTTPS** domain with a trailing slash, and configure `N8N_HOST` / `N8N_PROTOCOL` appropriately.
5. Set the **Phone Number ID** in `WhatsApp Business Cloud`, activate both workflows, and register the production callback URL in Meta.
6. Run workflow 01 to index documents and workflow 02 to verify retrieval before going live.

If you switch embedding models, update **both** `Embeddings Google Gemini` nodes **and** recreate the collection with the new dimension count; mismatched dimensions will make inserts and searches fail.

## Known limitations

- **Text messages only.** WhatsApp images, audio, documents, and captions are discarded by the filter; no OCR or transcription is built in.
- **Single shared collection.** There is no per-user or per-tenant document isolation, and no access control on retrieved chunks.
- **No reranking or hybrid search.** Retrieval is plain cosine similarity with `topK: 5`.
- **No document management UI.** To remove or replace a PDF, delete its chunks through the Qdrant dashboard/API and re-ingest.
- **Memory is in-process.** Buffer-window conversation memory is lost when n8n restarts; there is no persistent chat history in Postgres.
- **Scanned/encrypted PDFs are not supported** without preprocessing (OCR) since the loader extracts embedded text only.
- **Quick tunnels are ephemeral.** The `trycloudflare.com` URL changes on every restart; use a named tunnel or reverse proxy for stability.
- **WhatsApp messaging window.** Free-form replies are limited to 24 hours after the user's last message; older follow-ups require approved templates.
- **Not hardened for production.** TLS is expected to be terminated by an external proxy/tunnel, Qdrant has no auth by default, the n8n encryption key is a known development value, and Qdrant ports are published — acceptable for local development only; apply the checklist above before public hosting.
- **`pdfs/` is a convenience mount.** The directory is mounted at `/data/pdfs` but the default workflows do not read from or write to it.
