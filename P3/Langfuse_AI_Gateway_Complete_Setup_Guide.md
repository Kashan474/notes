# Langfuse AI Gateway + Gemini on Windows 11 (WSL2 + Docker Desktop): Complete A-to-Z Guide

**For:** Muhammad Nadeem | **Verified against:** Langfuse v4.94.0 OSS, Docker Engine 29.10.1, Compose v5.8.1 | **Guide date:** 8 Dec 2026
**Goal:** a local Langfuse with the AI Gateway, one Gemini (Google AI Studio) connection, a spending cap, working traces, and n8n connected to it.
**Expected time on a clean PC with this guide:** about 45-60 minutes, mostly image downloads (about 980 MB).

> The Langfuse AI Gateway is a **beta** feature. Settings and screens can change between versions. Where I could not verify something, the guide says so. Always prefer what your own screen and `/models` output show.

---

## 0. Read this first (it would have saved you hours)

These six lessons caused almost all of your lost time:

| # | Lesson | What went wrong |
|---|--------|-----------------|
| 1 | **Paste one command at a time.** | A pasted `export` line was swallowed by `read -s`, a stray backtick left bash waiting for a closing quote, and paste markers (`[200~`, `~`) ended up inside commands. |
| 2 | **The JWT private key must be a P-256 (ES256) key.** | A wrong key gave `503 gateway_unavailable` after `/models` worked fine. |
| 3 | **The three S3 secret variables must equal `MINIO_ROOT_PASSWORD`.** | A mismatch made Web fail with `Failed to upload JSON to S3`, so calls worked but Tracing stayed empty. |
| 4 | **Test with a fixed Gemini model ID, not an alias like `gemini-flash-latest`.** | The alias hit Google "high demand" 503s and timeouts (curl exit code 28). |
| 5 | **The model ID has the form `<connection name>:<model>`.** | `gemini-flash-latest` alone gave `400 invalid_model`. Always copy the ID from `/openai/v1/models`. |
| 6 | **Free-tier Gemini returns occasional 503/429.** | Use retries (3 tries, a few seconds apart) in scripts and n8n. |

**Never do these:**

- Never run `docker compose down -v` unless you want to **delete all Langfuse data** (use `docker compose stop` to pause).
- Never paste a key, password or `.env` content into chat, a repo or notes.
- Never commit `.env`, `.env.bak*` or gateway keys to Git.

---

## 1. What each tool does

| Tool | Role | Where it runs | Port |
|------|------|---------------|------|
| Windows 11 | Your PC | Host | - |
| WSL2 + Ubuntu | Linux environment for commands and Docker | Windows | - |
| Docker Desktop | Runs containers (WSL2 backend) | Windows | - |
| Git | Downloads the Langfuse repo | Ubuntu | - |
| `langfuse-web` | Langfuse UI + API, resolves gateway keys, receives traces | Container | 3000 |
| `langfuse-worker` | Processes trace events from the queue | Container | 3030 (localhost) |
| `langfuse-ai-gateway` | The endpoint your apps call; forwards to Gemini and records usage | Container | 3031 |
| ClickHouse | Stores traces for the Tracing page | Container | 8123/9000 (localhost) |
| MinIO | S3-compatible storage where Web saves incoming events | Container | 9090 and 9091 |
| Redis | Queue + gateway spend counter for budgets | Container | 6379 (localhost) |
| PostgreSQL | Stores users, organizations, connections, keys, budgets | Container | 5432 (localhost) |
| Google AI Studio (Gemini) | The LLM provider | Google cloud | - |
| `curl` | Test requests from Ubuntu | Ubuntu | - |
| n8n | Your automations; calls the gateway | Your PC (or elsewhere) | - |

**Request path:**

```
n8n / curl  ->  Gateway :3031  ->  asks Web to check the key  ->  Gemini (Google)
                    |
                    +-> uploads usage (model, tokens, cost, latency) to Web -> MinIO -> Worker -> ClickHouse -> Tracing page
```

---

## 2. Before you start

### 2.1 PC checklist

- Windows 11 with virtualization enabled in BIOS/UEFI (needed for WSL2).
- Free disk: at least 20 GB for images and data.
- RAM: the full stack is heavy (ClickHouse alone is hungry). Check yours in PowerShell:

```powershell
systeminfo | findstr /C:"Total Physical Memory"
```

### 2.2 Accounts

- A Google account for Google AI Studio (Gemini API key). Create the key there. **Check Google's current free-tier terms and keep the project free of any billing account** if you want a zero-cost setup.
- A GitHub account for your notes (optional).

---

## Phase A - WSL2 and Ubuntu

Open **Windows PowerShell as Administrator**:

```powershell
wsl --install -d Ubuntu
```

Restart the PC if asked. On first start Ubuntu asks for a Linux username and password (your username is `nadeem` on this PC). Then check:

```powershell
wsl --update
wsl -l -v
```

`Ubuntu` should show `VERSION 2`. If it shows `1`, run `wsl --set-version Ubuntu 2`.

### Cap WSL memory (prevents freezes)

WSL2 can take most of your RAM and freeze the PC or terminal. Create a limit (choose about half of your RAM; the values below assume 16 GB; use `memory=5GB` on an 8 GB PC):

```powershell
notepad $env:USERPROFILE\.wslconfig
```

Paste, save, close:

```ini
[wsl2]
memory=6GB
processors=4
swap=4GB
```

Apply it:

```powershell
wsl --shutdown
```

(Docker Desktop and Ubuntu restart on next use.)

---

## Phase B - Docker Desktop

1. Download Docker Desktop from docker.com and run the installer.
2. Choose **Use WSL 2 instead of Hyper-V**. (You used the **per-user installation**, which is fine.)
3. Start Docker Desktop and wait until it shows **Engine running**.
4. Go to **Settings -> Resources -> WSL Integration**, switch on **Ubuntu**, then **Apply & restart**.
5. Optional: **Settings -> General -> Start Docker Desktop when you sign in**.

Open Ubuntu and verify:

```bash
docker version
docker compose version
docker run --rm hello-world
```

You should see versions (Engine 29.10.1 and Compose v5.8.1 on your PC) and the "Hello from Docker!" message.

**If `docker: command not found` in Ubuntu:** Docker Desktop is not running, or WSL Integration for Ubuntu is off (step 4).

---

## Phase C - Terminal rules (do this once)

1. **Paste** with right-click or `Ctrl+Shift+V` (not `Ctrl+V`).
2. Turn off the paste markers that corrupted your commands:

```bash
bind 'set enable-bracketed-paste off'
echo "set enable-bracketed-paste off" >> ~/.inputrc
```

3. **One command (or one code block) per paste.** Look at the start and end of the line before pressing Enter: no `` ` ``, no `~`, no `[200~`.
4. Prefer **single-line commands**. Multi-line commands ending in `\` break easily.
5. `read -s` shows **nothing** while you type. Paste, then press Enter.
6. **`Ctrl+C`** cancels anything stuck. If you see lines starting with `>`, bash is waiting for a closing quote: press `Ctrl+C`.
7. **Variables vanish** when you close the terminal (`GHOST`, `GKEY`). Set them again each session.
8. Never press Tab on an empty line (it lists hundreds of Windows programs).

---

## Phase D - Get Langfuse

```bash
cd ~
git clone https://github.com/langfuse/langfuse.git
cd langfuse
```

If `~/langfuse` already exists, just `cd ~/langfuse`.

---

## Phase E - Create `.env` (the secrets file)

All commands run inside `~/langfuse`.

### E1. Fresh install (no `.env` yet)

This is the official script from the Langfuse docs. It writes a random value for every `# CHANGEME` secret and does not overwrite an existing `.env`:

```bash
if [ -f .env ]; then echo ".env exists, not overwriting"
elif ! command -v openssl >/dev/null; then echo "openssl not found, install it first"
else
PG=$(openssl rand -hex 16)
MINIO=$(openssl rand -hex 16)
cat > .env <<ENV
DATABASE_URL=postgresql://postgres:${PG}@postgres:5432/postgres
POSTGRES_PASSWORD=${PG}
SALT=$(openssl rand -hex 16)
ENCRYPTION_KEY=$(openssl rand -hex 32)
NEXTAUTH_SECRET=$(openssl rand -hex 32)
CLICKHOUSE_PASSWORD=$(openssl rand -hex 16)
REDIS_AUTH=$(openssl rand -hex 16)
MINIO_ROOT_PASSWORD=${MINIO}
LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY=${MINIO}
LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY=${MINIO}
LANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY=${MINIO}
ENV
fi
```

Why the pairs: `DATABASE_URL` contains the Postgres password, and the three S3 secrets must equal the MinIO root password. The script sets each pair from one value, which avoids your S3 problem. **Do not put spaces around `=` in `.env`.**

`NEXTAUTH_URL` is not needed: it defaults to `http://localhost:3000`.

### E2. Add the two AI Gateway keys

```bash
[ -n "$(tail -c1 .env 2>/dev/null)" ] && echo >> .env
echo "LANGFUSE_AI_GATEWAY_SERVICE_KEY=$(openssl rand -hex 32)" >> .env
printf '%s\n' "LANGFUSE_AI_GATEWAY_JWT_PRIVATE_KEY='$(openssl ecparam -name prime256v1 -genkey -noout | awk '{printf "%s\\n", $0}')'" >> .env
```

The first line starts a new line if `.env` does not end with one. The service key is a random shared secret between Web and the gateway. The JWT key must be **EC P-256** (`prime256v1`), stored as one single-quoted line with `\n` escapes. This is exactly what the command produces.

### E3. Optional: pin the version

Without a pin, `docker compose up -d --pull always` can move you to a newer release. To keep your tested version, add:

```bash
echo "LANGFUSE_IMAGE_TAG=4.94.0" >> .env
```

(Image tags have no `v` prefix. The tag must be newer than 4.75.0 for the gateway. If the pull fails with "manifest unknown", delete that line.)

### E4. Verify the file (prints no secret values)

Required variables present:

```bash
for v in DATABASE_URL POSTGRES_PASSWORD SALT ENCRYPTION_KEY NEXTAUTH_SECRET MINIO_ROOT_PASSWORD LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY LANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY LANGFUSE_AI_GATEWAY_SERVICE_KEY LANGFUSE_AI_GATEWAY_JWT_PRIVATE_KEY; do grep -q "^$v=" .env && echo "OK      $v" || echo "MISSING $v"; done
```

S3 secrets match the MinIO password:

```bash
a=$(grep '^MINIO_ROOT_PASSWORD=' .env | cut -d= -f2-)
for n in EVENT_UPLOAD MEDIA_UPLOAD BATCH_EXPORT; do b=$(grep "^LANGFUSE_S3_${n}_SECRET_ACCESS_KEY=" .env | cut -d= -f2-); [ "$a" = "$b" ] && echo "OK     $n" || echo "DIFFER $n"; done; unset a b
```

JWT key is one P-256 line (both should print `1`):

```bash
grep -c '^LANGFUSE_AI_GATEWAY_JWT_PRIVATE_KEY=' .env
grep -c 'BEGIN EC PRIVATE KEY' .env
```

`.env` is ignored by Git (should print a rule, not an error):

```bash
git check-ignore -v .env
```

### E5. If you must repair an existing `.env`

- **S3 secrets differ:** make them equal to the MinIO password (nothing is printed):

```bash
cp .env .env.bak
PW=$(grep '^MINIO_ROOT_PASSWORD=' .env | cut -d= -f2-)
sed -i '/^LANGFUSE_S3_.*_SECRET_ACCESS_KEY=/d' .env
[ -n "$(tail -c1 .env)" ] && echo >> .env
printf 'LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY=%s\nLANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY=%s\nLANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY=%s\n' "$PW" "$PW" "$PW" >> .env
unset PW
```

- **JWT key wrong:** delete the line and add a new one:

```bash
cp .env .env.bak
sed -i '/^LANGFUSE_AI_GATEWAY_JWT_PRIVATE_KEY=/d' .env
[ -n "$(tail -c1 .env)" ] && echo >> .env
printf '%s\n' "LANGFUSE_AI_GATEWAY_JWT_PRIVATE_KEY='$(openssl ecparam -name prime256v1 -genkey -noout | awk '{printf "%s\\n", $0}')'" >> .env
```

Afterwards run `rm -f .env.bak` (it contains secrets) and recreate the containers (Phase G).

> **Do not change `POSTGRES_PASSWORD`, `CLICKHOUSE_PASSWORD` or `REDIS_AUTH` on a machine that already has data.** The existing database volumes keep their old passwords, and the services then fail with authentication errors. Those are only safe to set on a fresh install (or after a deliberate reset, Section 12).

---

## Phase F - Bind ports to localhost only

By default, Docker publishes Web (3000), MinIO (9090) and the gateway (3031) on **all** network interfaces, so other devices on your network could reach them. Do not edit `docker-compose.yml` (it breaks `git pull`). Use an override file, which Compose loads automatically:

```bash
cat > docker-compose.override.yml <<'EOF'
services:
  langfuse-web:
    ports: !override
      - "127.0.0.1:3000:3000"
  langfuse-ai-gateway:
    ports: !override
      - "127.0.0.1:3031:3031"
  minio:
    ports: !override
      - "127.0.0.1:9090:9000"
      - "127.0.0.1:9091:9001"
EOF
cat docker-compose.override.yml
```

`!override` replaces the port list instead of adding to it (supported by your Compose v5). After Phase G, `docker compose ps` should show `127.0.0.1:3000->3000` etc. Windows apps still reach them through `localhost`. If Compose reports an error about this file, delete it (`rm docker-compose.override.yml`) and continue; the setup works without it.

---

## Phase G - Start Langfuse

```bash
docker compose up -d
```

Wait until ready (up to 5 minutes; the first start downloads images):

```bash
ok=; for i in $(seq 1 60); do curl -sf http://localhost:3000/api/public/health && { ok=1; break; }; sleep 5; done
[ -n "$ok" ] || echo "Not ready after 5 minutes, check: docker compose logs langfuse-web"
docker compose ps
```

Expected: `{"status":"OK","version":"..."}` and 7 services `Up` (ClickHouse, MinIO, Redis, Postgres `healthy`; gateway `healthy` after a few seconds).

Check the gateway:

```bash
curl -i http://localhost:3031/health
curl -i http://localhost:3031/ready
```

`/health` returns `200 {"status":"ok"}`. `/ready` returns `200` once the web URL and service key are set (it does **not** check Web or Google).

---

## Phase H - Langfuse UI setup

Open `http://localhost:3000`.

1. **Sign up** (there is no default login). Create your user.
2. **Create an organization** (for example `Flying_Colors_Academy`).
3. Open **AI Gateway** in the left sidebar. If it says "AI Gateway isn't deployed", Web is missing the two gateway keys or runs a version older than 4.75.0 (see Section 11).
4. Follow the setup wizard:

| Step | What to choose |
|------|----------------|
| 1. How gateway traffic is recorded | **Usage** (records model, tokens, cost, latency; no prompt or reply text). Project name: `ai-gateway`. |
| 2. Add a provider connection | Provider **Google AI Studio**, name e.g. `gemini`, paste your Gemini API key, save. Expect "Connection successful". |
| 3. Set spend budgets | Organization **$1 Monthly**, Default per user **$1 Monthly**, then **Save budgets**. |
| 4. Notify your team | **Skip for now** (solo setup). |
| 5. Create your own key | See below. |

**Choose Usage mode for anything with student or client data.** Full mode also stores prompts and replies. The docs name Organization settings -> AI Gateway -> Setup as the place to change the mode later, but that entry did not appear in your v4.94.0 Org Settings menu, so I could not verify where to change it. Treat Usage as the permanent choice.

### Enable a Gemini model

Open **AI Gateway -> Connections & Models**, open your connection, and enable one cheap, fixed model (a Flash-Lite type). `gemini-2.5-flash-lite` worked for you on 8 Dec 2026. Model names change, so list the current ones from Google when needed (this keeps your key out of shell history):

```bash
read -s -p "Gemini key: " GEMKEY; echo
curl -sS "https://generativelanguage.googleapis.com/v1beta/models" -H "x-goog-api-key: $GEMKEY" | grep '"name"'
unset GEMKEY
```

Each entry looks like `models/<id>`. The ID is the part after `models/`.

### Create the gateway key

**AI Gateway -> Gateway keys -> Create key:**

| Field | Choice |
|-------|--------|
| Issued as | My user |
| Name | `n8n-local` |
| Expiration | Skip (or set one, and put a reminder in your calendar; an expired key suddenly breaks n8n) |
| Spend budget | Skip (the per-user `$1` default applies; confirm it shows in the keys table) |
| Restrict models | Skip |

**Copy the key now** (assume it is shown only once) and store it in a password manager. Gateway keys are different from Langfuse project API keys (`pk-lf-...` / `sk-lf-...`); the gateway needs the **gateway key**, and you do not need project keys for this setup.

### About the spending cap (read honestly)

- The Langfuse budget is calculated by Langfuse from its own model prices. Requests already in flight can finish, so you can overshoot a little. At the limit the gateway returns `429 spend_limit_exceeded`.
- It is **not** a Google billing cap. With free-tier Gemini, Google charges you nothing, and the Langfuse budget is a safety net. Your real protection at Google is: no billing account linked to the AI Studio project (check Google's current terms and note the date).

---

## Phase I - Test the gateway from Ubuntu

### I1. Set variables (every new terminal)

```bash
cd ~/langfuse
export GHOST=http://localhost:3031
```

```bash
read -s -p "Gateway key: " GKEY; echo
```

Paste **only the key**, press Enter, then check the length (a real key is long, 30+ characters):

```bash
echo ${#GKEY}
```

### I2. List models and copy the exact ID

```bash
curl -sS $GHOST/openai/v1/models -H "Authorization: Bearer $GKEY" | grep -o '"id":"[^"]*"'
```

IDs look like `<connection name>:<model>`, for example `gemini:gemini-2.5-flash-lite`. If the list is empty (`"data":[]`), no model is enabled for the key (Section 11).

### I3. One chat call (single line; replace `MODEL_ID`)

```bash
curl -sS --max-time 60 $GHOST/openai/v1/chat/completions -H "Authorization: Bearer $GKEY" -H "Content-Type: application/json" -d '{"model":"MODEL_ID","messages":[{"role":"user","content":"Say hi in 5 words"}],"max_tokens":50}'
```

Expected: JSON with `"choices"`, the reply text, `"model":"gemini-2.5-flash-lite"` and token `"usage"`. Add `-i` after `curl` to see the HTTP status.

### I4. A reusable test script with retries (saves typing)

```bash
cat > ~/gw-test.sh <<'EOF'
#!/usr/bin/env bash
# Usage: ~/gw-test.sh "MODEL_ID"
GHOST=${GHOST:-http://localhost:3031}
MODEL="${1:?usage: gw-test.sh MODEL_ID}"
if [ -z "$GKEY" ]; then read -s -p "Gateway key: " GKEY; echo; fi
for i in 1 2 3; do
  out=$(curl -sS --max-time 60 "$GHOST/openai/v1/chat/completions" -H "Authorization: Bearer $GKEY" -H "Content-Type: application/json" -d "{\"model\":\"$MODEL\",\"messages\":[{\"role\":\"user\",\"content\":\"Say hi in 5 words\"}],\"max_tokens\":50}")
  echo "$out" | grep -q '"choices"' && { echo "$out"; exit 0; }
  echo "attempt $i failed: $(echo "$out" | head -c 200)"; sleep 5
done
exit 1
EOF
chmod +x ~/gw-test.sh
```

Run it: `~/gw-test.sh "MODEL_ID"`. It asks for the key and retries up to 3 times, which helps with Google's occasional 503.

### I5. Python version (optional)

```bash
python3 -m venv ~/gwenv && source ~/gwenv/bin/activate && pip install openai
```

```python
import os
from openai import OpenAI

client = OpenAI(base_url="http://localhost:3031/openai/v1", api_key=os.environ["GKEY"])
r = client.chat.completions.create(
    model="MODEL_ID",
    messages=[{"role": "user", "content": "Say hi in 5 words"}],
    max_tokens=50,
    extra_headers={"langfuse-session-id": "test-1"},
)
print(r.choices[0].message.content)
```

Export the key first (`export GKEY=...` typed in the terminal, never saved in a file or script).

---

## Phase J - Verify traces and budgets

Wait about 30 seconds after a **successful** call (only successful calls create a trace).

1. **Tracing:** open the project `ai-gateway` -> **Tracing**, set the time range to **Past 1 day** or longer, refresh. You should see a `GENERATION` named `openai.chat-completions` with the model, tokens and cost. Input and output are empty in Usage mode (expected).
2. **Budgets:** **AI Gateway -> Budgets** shows spend rising by a few millionths of a dollar per small call. A call like yours cost about `$0.0000035` in Langfuse's calculation.
3. **Logs (no S3 error means the storage path works):**

```bash
docker compose logs --since 3m langfuse-web | grep -i "S3" | cut -c1-200 | tail -5
```

Nothing printed = healthy.

### Test the budget cap (optional, 10 minutes)

Create a second key with a `$0.01` Spend budget, call until you get `429 spend_limit_exceeded`, then delete that key or use **Reset budget**. Do not exhaust your `$1` caps for this.

---

## Phase K - Connect n8n

**Where does your n8n run?**

| n8n location | Gateway URL to use |
|--------------|--------------------|
| On your Windows PC (Node.js / local) | `http://localhost:3031/openai/v1` |
| In Docker on this PC | `http://host.docker.internal:3031/openai/v1` |
| In the cloud (e.g. Railway) | **Cannot reach `localhost` on your PC.** Use direct Gemini credentials there, or expose the gateway through a proper TLS reverse proxy (not recommended for a local learning setup). |

**Option 1 - OpenAI Chat Model node:**

1. Create an **OpenAI** credential: API Key = your **gateway key**, Base URL = `http://localhost:3031/openai/v1`.
2. In the node, pick the model by ID and paste the exact ID from `/models`. If the dropdown does not load, switch the field to "By ID" / expression mode.
3. If the node offers a **Responses API** option, keep it **off**: the Google AI Studio route supports Chat Completions (and embeddings), not Responses. (I could not check the toggle name in your n8n version.)
4. In the node **Settings**, turn on **Retry On Fail**: Max Tries `3`, Wait Between Tries about `5000` ms.

**Option 2 - HTTP Request node (always works, shows exactly what is sent):**

- Method `POST`, URL `http://localhost:3031/openai/v1/chat/completions`
- Header `Authorization: Bearer <your gateway key>` (store it in an n8n credential, never in the workflow text)
- Header `Content-Type: application/json`
- Body (JSON): `{"model":"MODEL_ID","messages":[{"role":"user","content":"..."}],"max_tokens":200}`
- Settings: Retry On Fail, 3 tries.

Optional request headers that enrich traces (work in Usage mode too): `langfuse-session-id`, `langfuse-tags`, `langfuse-trace-name`, `langfuse-environment`.

Do **not** put the gateway behind your ngrok domain. Keep ngrok for the webhooks that need it.

---

## Phase L - Daily use and maintenance

| Task | Command (inside `~/langfuse`) |
|------|-------------------------------|
| Start (first start Docker Desktop and wait for "Engine running") | `docker compose up -d` |
| Wait until ready | the loop from Phase G |
| Status | `docker compose ps` |
| Stop, keep data | `docker compose stop` |
| Restart web + gateway (clears the key/model cache) | `docker compose restart langfuse-web langfuse-ai-gateway` |
| Recreate after `.env` changes | `docker compose up -d langfuse-web langfuse-worker langfuse-ai-gateway` |
| Logs | `docker compose logs --since 10m SERVICE \| cut -c1-250 \| tail -20` |
| Delete everything (DANGER, data loss) | `docker compose down -v` |

After rebooting Windows, start Docker Desktop first, then `docker compose up -d`. Containers use `restart: always`, so they usually come back by themselves once Docker is running.

### Back up what matters

Your organization, connections, keys and budgets live in PostgreSQL. Provider keys are stored encrypted with `ENCRYPTION_KEY`, so **keep a copy of `.env` in a password manager**. Without it, a restored database cannot decrypt your Gemini key.

```bash
docker compose exec -T postgres pg_dump -U postgres postgres > ~/langfuse-backup-$(date +%F).sql
ls -l ~/langfuse-backup-*.sql
```

(Traces are in ClickHouse and are not covered; for a learning setup that is fine.) Do not commit backups.

### Upgrade (rarely; read release notes first)

```bash
git pull
docker compose up -d --pull always
```

Back up first. If you pinned `LANGFUSE_IMAGE_TAG`, change it deliberately.

### Disk and memory

- `docker system df` shows Docker disk use. Docker's default logs do not rotate; if disk fills, configure `max-size` / `max-file` for the `json-file` log driver, then recreate containers.
- If Windows slows down or Ubuntu freezes: check your `.wslconfig` limit, close heavy apps, then `wsl --shutdown` and restart Docker Desktop.

---

## 11. Troubleshooting table (symptom -> cause -> fix)

Always note the `langfuse-request-id` header of a failing request when reporting a problem.

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| UI says "AI Gateway isn't deployed" | Web lacks the two gateway keys, or runs a Langfuse version older than 4.75.0, or `LANGFUSE_AI_GATEWAY_DEPLOYED=false` | Add keys (E2), `docker compose up -d langfuse-web langfuse-ai-gateway`; check `docker compose ps` image tags |
| `/ready` returns `503 unconfigured` | Service key missing in `.env` | Add `LANGFUSE_AI_GATEWAY_SERVICE_KEY` (E2), recreate |
| `invalid_api_key` | Variable holds wrong text (paste problem), a project key was used instead of a gateway key, or the key was revoked | `echo ${#GKEY}` for length; re-run `read -s`; create a new gateway key |
| `/models` returns `"data":[]` | No model enabled for the key (or key restricted) | Enable a model in Connections & Models, remove model restrictions on the key, `docker compose restart langfuse-web langfuse-ai-gateway` |
| `400 invalid_model` | Wrong ID format | Copy the exact ID from `/openai/v1/models` (`<connection>:<model>`) |
| `503 gateway_unavailable` after about 40 ms; Web log says "JWT signing keys must use the P-256 curve" | JWT key is not P-256 | E5 (JWT repair), recreate web and gateway |
| `503 UNAVAILABLE` "high demand", or curl exit 28 (timeout) | Google overloaded (often on `-latest` aliases) | Retry, use a fixed model ID, add retries in n8n and scripts |
| `429 spend_limit_exceeded` | Langfuse budget reached | Raise it or use **Reset budget** under AI Gateway -> Budgets |
| `400 spend_limit_unpriced_model` | No price for that model in Langfuse (my reading of the code) | Add a custom model price in Langfuse's model settings, or pick a priced model |
| `503` only on keys with a budget | Gateway cannot reach Redis | `docker compose ps` for `redis`; keep `REDIS_AUTH` consistent; recreate gateway |
| Calls work, Tracing empty; Web log "Failed to upload JSON to S3"; gateway log "telemetry upload failed" | S3 secrets differ from `MINIO_ROOT_PASSWORD` | E4 check, E5 repair, recreate web, worker, gateway |
| Calls work, Tracing empty, no errors | Time range too narrow, wrong project, or just delay | Past 1 day or more; open project `ai-gateway`; wait 1 minute; make a successful call |
| `[200~` or `~` inside commands; odd `>` prompts | Bracketed paste / unbalanced quote | `Ctrl+C`; Phase C |
| `command not found` for pasted text | A previous line swallowed the paste | One command per paste |
| Services crash with database or ClickHouse "authentication failed" after editing `.env` | Existing volumes keep old passwords | Revert the changed password, or do a deliberate reset (Section 12) |
| "port is already allocated" (3000, 3031, 9090) | Another program uses the port | Stop it, or change the host side of the mapping in the override file |
| `docker: command not found` in Ubuntu | Docker Desktop not running, or WSL Integration off | Start Docker Desktop; enable Ubuntu under WSL Integration |
| n8n cannot connect | n8n is in the cloud or in Docker | See Phase K table |
| Ubuntu or PC freezes | WSL using too much RAM | `.wslconfig` limit (Phase A), close apps, `wsl --shutdown` |

### Ten-second diagnosis bundle

```bash
cd ~/langfuse
docker compose ps
curl -sf http://localhost:3000/api/public/health; echo
curl -i http://localhost:3031/ready
docker compose logs --since 10m langfuse-ai-gateway | cut -c1-250 | tail -20
docker compose logs --since 10m langfuse-web | grep -i -E "error|fail|S3|jwt" | cut -c1-250 | tail -20
```

Read the **gateway log** first: `error.origin="provider"` means Google; `error.origin="control_plane"` means Langfuse Web.

---

## 12. Deliberate full reset (last resort)

This **deletes all Langfuse data** (organizations, connections, budgets, traces). Use it only after backing up `.env`:

```bash
cd ~/langfuse
cp .env ~/langfuse.env.backup
docker compose down -v
rm .env
```

Then redo Phases E to J. You must re-add the Gemini key and create new gateway keys.

---

## 13. Security checklist

- [ ] `.env` is ignored by Git (`git check-ignore -v .env` prints a rule) and never copied into notes or chat.
- [ ] Ports bound to `127.0.0.1` (Phase F) and checked with `docker compose ps`.
- [ ] Gateway key and Gemini key kept only in a password manager and n8n credentials.
- [ ] Gateway is not exposed through ngrok or a public URL.
- [ ] Recording mode is **Usage** for anything involving students or clients.
- [ ] `.env.bak*` files deleted.
- [ ] Backup file (`langfuse-backup-*.sql`) and a copy of `.env` stored safely, not committed.
- [ ] If a key was ever pasted somewhere public: revoke it (gateway key in Langfuse, Gemini key in Google AI Studio) and create a new one.

---

## 14. Definition of done (take screenshots with keys and IDs hidden)

- [ ] `docker compose ps` shows all services `Up` (healthy where applicable), ports on `127.0.0.1`.
- [ ] `/ready` returns `200`.
- [ ] `/models` lists your model; a chat call returns `"choices"`.
- [ ] Tracing shows the generation with model and tokens.
- [ ] Budgets page shows the `$1` monthly caps and small spend.
- [ ] One n8n workflow calls the gateway with Retry On Fail on.
- [ ] A backup file and `.env` copy exist outside the repo.

**Time rule (your stuck rule):** if something fails, run the diagnosis bundle, give it 45 minutes, then write down the exact error and skip. This setup is a side tool for your roadmap; do not rebuild it unless it is actually broken.

---

## 15. Quick command cheat sheet

```bash
# every session
cd ~/langfuse && docker compose up -d && docker compose ps
export GHOST=http://localhost:3031
read -s -p "Gateway key: " GKEY; echo

# list models / test
curl -sS $GHOST/openai/v1/models -H "Authorization: Bearer $GKEY" | grep -o '"id":"[^"]*"'
~/gw-test.sh "MODEL_ID"

# end of day
docker compose stop
unset GKEY
```

---

## 16. Sources checked on 8 Dec 2026, and what I could not verify

**Sources:** the Langfuse `docker-compose.yml` on GitHub (main), the Langfuse Docker Compose deployment guide, the Langfuse self-hosted AI Gateway configuration page, and the Langfuse AI Gateway tracing and budgets docs.

**Not verified on your machine (check before relying on them):**

- The exact wording or location of some Docker Desktop and Google AI Studio screens.
- Whether `!override` in the override file works as expected on your Compose (it should; delete the file if Compose complains).
- The name of n8n's "Responses API" option, and how your n8n version lists models.
- That `spend_limit_unpriced_model` means "model has no price in Langfuse" (inferred from the error code).
- Google's current free-tier terms and limits (they change; read them yourself and note the date).
- Where to change the recording mode later in v4.94.0 (the docs path did not match your menu).
