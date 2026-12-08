# P3: Tooling Setup (VS Code, Docker + WSL2, Accounts, `.env`)

**Phase:** Pre-Work | **Day:** P3 | **Date:** 7 Dec 2026 | **Time:** 4 hours (09:00-13:00)
**Source:** AI_Roadmap_Study_Timetable_Client_Focused.xlsx, Timetable rows 5-6

---

## 1. Goal of the day

Get a safe, working workstation before any LLM code is written.

**Done when (from the XLSX):**
1. `docker run hello-world` runs successfully.
2. Accounts are created (Langfuse + one LLM provider) **with spending caps**.
3. API keys exist **only** in `.env`, and `.env` is in `.gitignore`.

**Why it matters:** A loop bug against a paid API can burn money in minutes. A leaked key in a public repo can be found and abused quickly. Both are career-damaging for a freelancer. Set caps first, then write code.

---

## 2. Block 1 (09:00-11:00): Learn and install

### 2.1 VS Code

| Item | Purpose |
|---|---|
| VS Code | Main editor for the whole sprint |
| Python extension | Run, debug and select interpreters |
| Pylance | Type checking and autocomplete (helps with type hints and Pydantic) |
| Ruff | Fast linter and formatter (CI will run `ruff` on Day 6) |

**Quick checks**
- Open the project folder (not a single file).
- `Ctrl+Shift+P` > "Python: Select Interpreter" > pick the project's `.venv`.
- Open the integrated terminal: `` Ctrl+` ``.

### 2.2 WSL2 (Windows Subsystem for Linux)

**What it is:** A lightweight Linux environment inside Windows.
**Why Docker needs it:** Docker containers are Linux-based. Docker Desktop on Windows uses WSL2 to run them.

```powershell
# Run PowerShell as Administrator
wsl --install          # installs WSL2 + default Ubuntu; restart when asked
wsl --status           # check the default version is 2
wsl -l -v              # list installed distros and their versions
```

**Common blocker:** Virtualization disabled in BIOS/UEFI. Symptom: the install or Docker start fails with a virtualization error. Fix: enable virtualization in BIOS (the setting name depends on the PC maker), then retry.

### 2.3 Docker: core concepts

| Term | Meaning (one line) |
|---|---|
| Image | A read-only blueprint (code + dependencies + OS layer) |
| Container | A running instance of an image |
| Registry | Where images are stored (Docker Hub) |
| Port mapping | `-p host:container`, exposes a container port on your PC |
| Volume | Storage that outlives a container (used later for Postgres) |

**Mental model:** image = recipe, container = the cooked dish. You can cook many dishes from one recipe.

### 2.4 The 5 core commands (required by the timetable)

| Command | What it does |
|---|---|
| `docker run` | Create and start a container from an image |
| `docker ps` | List running containers (`-a` shows stopped ones too) |
| `docker images` | List images stored on your PC |
| `docker stop` | Stop a running container |
| `docker rm` | Delete a stopped container |

**Practice sequence**
```powershell
docker --version
docker run hello-world                       # prints a success message, then exits
docker run -d --name web -p 8080:80 nginx    # run in background, open http://localhost:8080
docker ps                                    # web should be listed
docker images                                # hello-world and nginx should be listed
docker stop web
docker ps -a                                 # web is now "Exited"
docker rm web
```

**Useful flags**
| Flag | Meaning |
|---|---|
| `-d` | Detached (run in background) |
| `--name` | Give the container a readable name |
| `-p 8080:80` | Map host port 8080 to container port 80 |
| `--rm` | Auto-delete the container when it stops |

**Extra commands to know (not required today)**
```powershell
docker logs web        # see container output
docker rmi nginx       # delete an image
docker rm -f web       # force-remove a running container
```

---

## 3. Block 2 (11:00-13:00): Hands-on

### 3.1 Verify Docker
```powershell
docker run hello-world
```
Expected: a message starting with "Hello from Docker!". Take a screenshot as evidence.

### 3.2 Accounts

| Account | Notes |
|---|---|
| Langfuse (Cloud, Hobby) | Free, no credit card needed |
| One LLM provider | Pick **one** (one tool per layer) |

**Verified on 7 Dec 2026 (re-check before relying on them; limits change):**
- Langfuse Hobby: 50k units per month, 2 users, 30-day data access. A unit is a trace, an observation or a score. One LLM call can create several units.
- Gemini API: new accounts start on the Free Tier (no billing attached, so no overspend). Monthly spend caps per project are set in Google AI Studio under Spend > Monthly spend cap, once billing is linked.
- OpenAI and Anthropic: set an enforced monthly limit in the provider console. A spend alert is **not** a cap; it only notifies.
- Paid providers usually need an international card. Gemini free tier avoids that to start.

**Order of operations (do not change it):**
1. Create the account.
2. Set the hard monthly cap (for example a small USD amount; check the live USD/PKR rate).
3. Only then generate an API key.

### 3.3 Storing keys safely with `.env`

**Rules**
- Keys live only in `.env`.
- `.env` is listed in `.gitignore` **before** the first commit.
- Commit `.env.example` with placeholder values so others know which variables exist.
- Never paste a key into chat, screenshots, issues or notes. Redact it.

**Files**

`.env` (never committed)
```
LLM_API_KEY=your_key_here
LANGFUSE_PUBLIC_KEY=your_public_key_here
LANGFUSE_SECRET_KEY=your_secret_key_here
```

`.env.example` (committed, placeholders only)
```
LLM_API_KEY=
LANGFUSE_PUBLIC_KEY=
LANGFUSE_SECRET_KEY=
```

`.gitignore`
```
.env
.venv/
__pycache__/
```

**PowerShell**
```powershell
uv add python-dotenv                  # or: pip install python-dotenv
Add-Content .gitignore ".env"
git check-ignore -v .env              # must print the .gitignore rule that matches
git status                            # .env must NOT appear in the list
```

**Load keys in Python without printing them**
```python
from dotenv import load_dotenv
import os

load_dotenv()                          # reads .env into environment variables
key = os.getenv("LLM_API_KEY")
print(bool(key))                       # True or False, never print the key itself
```

**If `.env` was ever committed by mistake**
```powershell
git rm --cached .env
```
Then **revoke and recreate the key**. Removing it from history is not enough because the old key may already be exposed.

---

## 4. Self-check questions (write your own answers)

1. Why does Docker Desktop on Windows need WSL2?
   Ans: ______________________
2. What is the difference between an image and a container?
   Ans: ______________________
3. What does `-p 8080:80` do?
   Ans: ______________________
4. Why do we set a spending cap before generating an API key?
   Ans: ______________________
5. Why commit `.env.example` but not `.env`?
   Ans: ______________________
6. What is the difference between a spend alert and a hard limit?
   Ans: ______________________

---

## 5. Troubleshooting log

| Problem | Likely cause | Fix |
|---|---|---|
| `wsl --install` fails | Not running as Administrator, or virtualization off | Run PowerShell as Admin; enable virtualization in BIOS |
| Docker Desktop will not start | WSL2 not ready or needs restart | `wsl --status`, update WSL, restart the PC |
| `docker: command not found` | Docker Desktop not running or PATH not refreshed | Start Docker Desktop, open a new terminal |
| Port already in use | Another app uses 8080 | Change to `-p 8081:80` |
| `.env` shows in `git status` | Added to `.gitignore` after it was tracked | `git rm --cached .env`, then commit |
| `os.getenv` returns `None` | Wrong folder, missing `load_dotenv()`, or typo in the name | Run from the project folder; check variable names |

**Stuck rule:** stuck 45 minutes, write the exact error and what you tried, search, then ask. Still stuck after 30 more minutes, skip it and return on the review day.

---

## 6. Evidence checklist (for the "done when" criteria)

- [ ] Screenshot: `docker run hello-world` success output
- [ ] Screenshot: Langfuse account created
- [ ] Screenshot: LLM provider spending cap set (key hidden)
- [ ] Terminal output: `git check-ignore -v .env`
- [ ] Terminal output: `git status` without `.env`
- [ ] `.env.example` committed to GitHub
- [ ] This notes file pushed to the notes repo

---

## 7. Task checklist

**Block 1: 09:00-11:00**
- [ ] Install VS Code + Python, Pylance, Ruff
- [ ] `wsl --install`, restart, `wsl --status`
- [ ] Install Docker Desktop, `docker --version`
- [ ] Run the 5-command practice sequence
- [ ] Write notes

**Block 2: 11:00-13:00**
- [ ] `docker run hello-world`
- [ ] Create the Langfuse account
- [ ] Create the LLM provider account, set the hard cap, then create the key
- [ ] Create `.env` and `.env.example`
- [ ] Confirm `.env` is ignored by Git
- [ ] Test loading keys with python-dotenv
- [ ] Commit and push

---

## 8. Key takeaways

- Caps first, keys second, code last.
- A container is a running copy of an image; a volume keeps data after it stops.
- `.env` stays local, `.env.example` is shared.
- An alert tells you about spending; only a hard limit stops it.
- If a secret leaks, revoke it. Deleting the file is not enough.

## 9. Tomorrow (P4)

Core Python self-check (functions, classes, dicts, try/except, JSON), then a preview of pytest and async/await. Practice: a small JSON-processing program with one passing pytest test.

---

**My notes:** ______________________
