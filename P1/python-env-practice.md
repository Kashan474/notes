# P1 Practice Log: Python Environments, Packages and `requests`

> **How to use this file:** it is a model for writing a practice log. Every `<paste ...>` slot must be replaced with your own real output. Tick a box only after you have run the step. Delete this note before committing.

**Author:** Muhammad Nadeem | **Day:** `<N>` | **Date:** `<date>` | **Hours:** `<h>`

---

## 1. Goal

Set up an isolated Python environment, install a package, call a web API with `requests`, record dependencies, and keep secrets and generated files out of Git.

## 2. Setup used

| Item | Value |
|---|---|
| OS and shell | Windows, PowerShell (VS Code terminal) |
| Python version | `<paste output of: python --version>` |
| Environment tool | `venv` + `pip` (uv tried only in a separate test folder) |
| Project folder | `Py_Projects` |

## 3. Tasks

| # | Task | Command | Done | Evidence |
|---|---|---|---|---|
| 1 | Create environment | `py -m venv venv` | [ ] | `venv/` folder exists |
| 2 | Activate it | `.\venv\Scripts\Activate.ps1` | [ ] | `(venv)` in prompt |
| 3 | Confirm it is the venv Python | `Get-Command python \| Select-Object Source` | [ ] | `<paste path>` |
| 4 | Install `requests` | `pip install requests` | [ ] | `<paste last lines of install output>` |
| 5 | Run first API call | `python first_request.py` | [ ] | `<paste output showing 200>` |
| 6 | Save dependencies | `pip freeze > requirements.txt` | [ ] | `<paste file contents>` |
| 7 | Compare `pip list` and `pip freeze` | both commands | [ ] | one-line difference in your own words |
| 8 | Ignore generated files | `.gitignore` entries | [ ] | `<paste .gitignore>` |
| 9 | Commit and push | `git add`, `git commit`, `git push` | [ ] | `<repo link>` / `<commit link>` |

## 4. Code

`first_request.py`

```python
import requests

url = "https://api.github.com/users/octocat"

response = requests.get(url, timeout=10)
response.raise_for_status()

print(response.status_code)
data = response.json()
print(data["login"])
print(data["public_repos"])
```

**Output from my run:**

```text
<paste your real terminal output here>
```

## 5. Challenge exercise: GitHub user lookup with error handling

Requirement: call the API for my own username, print name, public repos and followers, and handle failure without crashing.

My version: `github_user.py` (write this yourself, then paste it here)

```python
<paste your own code>
```

| Test | Expected | My result |
|---|---|---|
| Valid username | Name, repos, followers printed | `<paste>` |
| Username that does not exist | Clear message for a 404 | `<paste>` |
| Internet turned off | Clear message, no traceback | `<paste>` |

## 6. Problems I hit and how I fixed them

### Problem 1: PowerShell blocked `Activate.ps1`

| | |
|---|---|
| **Error** | `File ...\Activate.ps1 cannot be loaded because running scripts is disabled on this system` (`PSSecurityException`, `UnauthorizedAccess`) |
| **Cause** | PowerShell execution policy blocks scripts |
| **Fix** | `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, then activate again |
| **Permanent option** | `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` |
| **Avoid next time** | Run the fix once per new terminal, or set the CurrentUser policy once |

### Problem 2: `uv add requests` failed

| | |
|---|---|
| **Error** | `No pyproject.toml found in current directory or any parent directory` |
| **Cause** | `uv add` only works inside a uv project. My folder was a plain pip/venv folder. |
| **Fix** | Use `pip install requests` in the venv. For uv, run `uv init` first, in a separate test folder. |
| **Avoid next time** | One tool per project. Do not mix pip and uv in the same folder. |

### Problem 3: Python version mismatch

| | |
|---|---|
| **Observation** | VS Code showed Python 3.14, the plan uses 3.12 |
| **Risk** | Some packages lag behind new Python versions |
| **Action** | Stay on the current version unless an install fails. Then rebuild with `py -3.12 -m venv venv`. |

## 7. What I learned

| Question | My answer (write in your own words) |
|---|---|
| What is `requests`? | `<...>` |
| What does `requirements.txt` store? | `<...>` |
| `pip list` vs `pip freeze` | `<...>` |
| What does activate change? | `<...>` |
| What is `uv`, and why did I not use it for P1? | `<...>` |
| What happens when I delete the venv folder? | `<...>` |

## 8. Git hygiene

`.gitignore`

```text
.env
venv/
.venv/
__pycache__/
*.pyc
```

| Committed | Never committed |
|---|---|
| `*.py`, tests | `.env` (keys, secrets) |
| `requirements.txt` | `venv/`, `.venv/` |
| `README.md`, `.gitignore` | `__pycache__/`, `*.pyc` |

## 9. Reproduce from scratch

```powershell
git clone <repo link>
cd <repo folder>
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python first_request.py
```

## 10. Status

`Day <N> | <hours> | <done / partly / not done> | <blocker>`

## 11. Next step

`<one sentence: what you will do next>`
