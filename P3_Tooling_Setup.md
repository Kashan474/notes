# P3 - Tooling Setup: VS Code, Docker (WSL2), Accounts

> **Phase:** Pre-Work | **Day:** P3 | **Date:** 2026-12-07 | **Planned:** 4 h | **Actual:** ___ h
>
> **Done when (from timetable):**
> - Notes written; practice committed or saved.
> - `hello-world` container runs; accounts created with spending caps; keys only in `.env`.
>
> **Status line:** `P3 | ___ h | done / partly / not done | blocker: ___`

*How to use this file: replace every `___` and every italic hint. Write in your own words. Never paste a key, password, token or `.env` content anywhere in this file.*

---

## 1. Checklist with evidence

| # | Item | Done? | Evidence (screenshot name, command output, date) |
|---|------|-------|--------------------------------------------------|
| 1 | WSL2 + Ubuntu working | done | WLS-2_working + Ubuntu_working |
| 2 | Docker Desktop installed (WSL2 backend, Ubuntu integration on) | done | docker_desktop_on |
| 3 | `docker version` and `docker compose version` work inside WSL | done | docker &  docker_compose_version |
| 4 | VS Code installed | done | Vs_Code_installed |
| 5 | Extensions: Python, Pylance, Ruff | done | Python, Pylance, Ruff |
| 6 | `docker run hello-world` runs | done | docker_run_hello_word |
| 7 | Langfuse account/org created | done | ___ |
| 8 | One LLM provider account created | done | Gemini (googe.ai.studio) |
| 9 | Spending cap set on provider (see section 4) | done | ___ |
| 10 | Keys stored only in `.env`, and `.env` is ignored by Git | done | ___ |

---

## 2. VS Code

### 2.1 Extensions

| Extension | What it does (my words) | How I checked it works |
|-----------|-------------------------|------------------------|
| Python | Helps to write the python code | ___ |
| Pylance | Python programming server | ___ |
| Ruff | Used for programming formating | ___ |

*Hint: Pylance and Ruff both show warnings. What is the difference between "type/intellisense" help and "linting/formatting"?*

### 2.2 Settings or shortcuts I changed (optional)

- ___

---

## 3. Docker + WSL2

### 3.1 Why Docker needs WSL2 on Windows (2-3 sentences, my words)
Because, the docker basically runs on Linux, so for installation of docker on window, the WSL (Window subsystem for Linux) is required
___

### 3.2 My install

- Install type: Docker Desktop, per-user installation, WSL 2 backend, WSL integration enabled for Ubuntu *(verify this is still true)*
- Docker Engine: 29.10.1 | Compose: v5.8.1 *(re-check with `docker version` and `docker compose version`; paste the first lines below)*

```text
docker version: 29.10.1
Docker Compose version: v5.8.1
```

### 3.3 The five core commands

| Command | What it does (my words) | Example I ran | What I saw |
|---------|-------------------------|---------------|------------|
| `docker run` | Creates and starts a new container from an image (downloading the image first if needed) | `docker run ___` | ___ |
| `docker ps` | Shows containers that are currently running (-a shows all containers, including stopped ones). | `docker ps ___` | ___ |
| `docker images` | Lists all Docker images downloaded or built on my machine. | `docker images ___` | ___ |
| `docker stop` | Gracefully stops a running container. | `docker stop ___` | ___ |
| `docker rm` | Deletes one or more stopped containers (-f forces removal of a running one). | `docker rm ___` | ___ |

*Hints: What does `-a` change on `docker ps`? What do `-d`, `--name` and `--rm` change on `docker run`? Can you `rm` a running container?*

### 3.4 hello-world

Command I ran:

```bash
docker run hello-world
```

Output (trimmed to the key lines):

```text
Hello from Docker!
```

What happened, step by step (my words):

 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.
*Hint: client, daemon, image pull from a registry, container created and run.*

### 3.5 Image vs container (my words)

___

---

## 4. Accounts and spending controls

| Service | Where it runs | Name | Cap type | Cap value | Evidence | Date checked |
|---------|---------------|------|----------|-----------|----------|--------------|
| Langfuse | Self-hosted on my PC (localhost:3000) | Flying_Colors_Academy | Langfuse AI Gateway budget | $1 Monthly (Organization and Default per user) *(confirm)* | Screenshot of the Budgets page: ___ | ___ |
| LLM provider: Google AI Studio (Gemini) | Google cloud | Gemini-2.5-flash-lite | Monthly | $ 0 | No-Budget | 08 Dec, 2026 |

**Honest limits of these caps (fill in what I verified):**

- A Langfuse budget is calculated by Langfuse from its own model prices, and requests already in flight can finish and overshoot. It is **not** a Google billing cap. My understanding: ___
- For Google, my real protection is: ___ *(Hint: is a billing account linked to the AI Studio project? Check Google's current free-tier terms and write the date you checked.)*
- Gateway key name: `n8n-local` *(name only; never write the key value)*

---

## 5. Secrets hygiene: `.env` and `.gitignore`

Checks I ran (from inside a Git repo, in WSL):

```bash
git check-ignore -v .env        # should print the .gitignore rule that matches
git ls-files | grep -i "\.env"  # should print nothing
```

Output:

```text
.gitignore:48:.env*     .env

.env.dev-azure.example
.env.dev-oci.example
.env.dev-redis-cluster.example
.env.dev.example
.env.prod.example
.env.test.example
```

My rules (tick when true):

- [x] `.env` is listed in `.gitignore` in every project
- [x] I created `.gitignore` **before** the first commit
- [x] No key was ever committed (if one was: rotate it, because deleting the file does not remove it from history)
- [x] A `.env.example` with fake placeholder values is how I show required variables

---

## 6. Troubleshooting log (edit so it is true for me)

| Symptom | Cause | Fix | My lesson (own words) |
|---------|-------|-----|-----------------------|
| `invalid_api_key` | `read -s` swallowed a pasted line, so the key variable held the wrong text | Paste the key alone; check length with `echo ${#VAR}` | ___ |
| Models list empty, then `invalid_model` | No model enabled on the connection; model ID format is `<connection name>:<model>` | Enable a model; copy the exact ID from `/openai/v1/models` | ___ |
| Gateway `503 gateway_unavailable` | JWT private key in `.env` was not a P-256 key | Generate a P-256 key with `openssl ecparam -name prime256v1` and recreate the containers | ___ |
| Gemini `503 UNAVAILABLE` / curl exit 28 | Upstream overload on the `-latest` alias | Use a fixed model ID; add retries | ___ |
| Gateway worked but Tracing was empty | Web could not upload to MinIO (S3 secret differed from the MinIO password) | Set the three S3 secret variables equal to the MinIO password; recreate web, worker, gateway | ___ |
| Terminal looked frozen | Stray backtick / paste markers | `Ctrl+C`; turn off bracketed paste | ___ |

---

## 7. Self-check (answer without looking anything up)

1. What is the difference between a Docker image and a container?
   - Image vs. container: A Docker image is a read-only template with code and dependencies, while a container is a live, isolated running instance created from that image.
2. Why use WSL2 for Docker on Windows?
   - WSL2 for Docker on Windows: WSL2 provides a real Linux kernel so Linux containers run natively with faster file I/O and lower overhead than a full virtual machine.
3. Why set spending caps before writing any LLM code?
   - Spending caps before LLM code: Bugs like infinite loops or runaway retries can trigger rapid API calls, and a provider spending cap blocks runaway charges before they happen.
4. If I committed `.env` by mistake, why is adding it to `.gitignore` afterwards not enough?
   - .gitignore after committing .env: .gitignore only ignores untracked files; secrets already committed stay in Git history and require key rotation plus history cleanup.
5. How is a Langfuse budget different from a cap at the LLM provider?
   - Langfuse budget vs. LLM provider cap: Langfuse tracks token costs and sends alerts without blocking API calls, while a provider cap enforces a hard billing limit that rejects requests.

---

## 8. Stuck points (stuck rule: 45 min, then write error + what I tried, search, ask; 30 more min, skip)

| What I got stuck on | Minutes lost | What finally worked |
|---|---|---|
| Pasted commands got mangled: `invalid_api_key`, `[200~` inside commands, stray `>` prompts. `read -s` swallowed a pasted line, so my key variable held the wrong text. | ~20 | I now paste one command at a time and press `Ctrl+C` to cancel a stuck prompt. I turned off paste markers with `bind 'set enable-bracketed-paste off'` and `echo "set enable-bracketed-paste off" >> ~/.inputrc`. I check the key with `echo ${#GKEY}` (it must not be 0). |
| `/openai/v1/models` returned `"data":[]`, then `400 invalid_model`. | ~15 | I enabled a model under AI Gateway > Connections & Models, then ran `docker compose restart langfuse-web langfuse-ai-gateway`. I copy the exact model ID from `curl -sS $GHOST/openai/v1/models -H "Authorization: Bearer $GKEY"`. The format is `<connection name>:<model>`. |
| Gateway returned `503 gateway_unavailable` right after `/models` worked. | ~30 | The Langfuse Web log said the JWT key must use the P-256 curve. I regenerated it with `openssl ecparam -name prime256v1 -genkey -noout` as one single-quoted line in `.env`, then ran `docker compose up -d langfuse-web langfuse-ai-gateway`. |
| Gemini `503 UNAVAILABLE` ("high demand") and `curl` exit code 28 (timeout) on `gemini-flash-latest`. | ~40 | I stopped using the `-latest` alias and used a fixed model ID (`gemini-2.5-flash-lite`). I add `--max-time 60` to `curl` and retry 2-3 times, because the free tier is flaky. |
| Calls returned `200`, but Tracing showed "Waiting for first trace". The Web log said `Failed to upload JSON to S3`. | ~45 | I made the three `LANGFUSE_S3_*_SECRET_ACCESS_KEY` values in `.env` equal to `MINIO_ROOT_PASSWORD`, then ran `docker compose up -d langfuse-web langfuse-worker langfuse-ai-gateway`. I checked with `docker compose logs --since 3m langfuse-web` (no S3 error) and Tracing set to Past 1 day. |
| Ubuntu froze, and `curl` printed nothing after I reopened it. | ~10 | I closed and reopened Ubuntu, then set `GHOST` and `GKEY` again, because shell variables are lost when the terminal closes. Next time: `wsl --shutdown`, restart Docker Desktop, and cap WSL memory in `%USERPROFILE%\.wslconfig`. |

Your template still had placeholder text, so I used the real issues from this chat instead. The minutes are my estimates from the timestamps. Please adjust them to your own time.

---

## 9. Evidence and commit

- Notes file: `notes/P3_Tooling_Setup.md`
- Commit message: `P3: tooling setup notes (VS Code, Docker WSL2, accounts, .env hygiene)`
- GitHub link: https://github.com/Kashan474/notes/blob/main/P3_Tooling_Setup.md
- Screenshots kept (keys and IDs hidden): ___

---

## 10. Handoff to P4 (today)

- P4 tasks: core Python self-check, pytest preview, async/await preview, then a small JSON program with a class, error handling and one passing pytest test.
- First task tomorrow/today: ___
- Anything unfinished from P3 that I will not carry silently: ___
