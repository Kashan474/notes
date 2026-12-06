# P1 Practice Log: Python Environments, Packages and `requests`


**Author:** Muhammad Nadeem | **Day:** `P1` | **Date:** `04-12-2026` | **Hours:** `8`

---

## 1. Goal

Set up an isolated Python environment, install a package, call a web API with `requests`, record dependencies, and keep secrets and generated files out of Git.

## 2. Setup used

| Item | Value |
|---|---|
| OS and shell | Windows, PowerShell (VS Code terminal) |
| Python version | `Python 3.14.7` |
| Environment tool | `venv` + `pip` |
| Project folder | `Py_Projects` |

## 3. Tasks

| # | Task | Command | Done | Evidence |
|---|---|---|---|---|
| 1 | Create environment | `py -m venv venv` | ✅ | `venv/` folder exists |
| 2 | Activate it | `.\venv\Scripts\Activate.ps1` | ✅ | `(venv)` in prompt |
| 3 | Confirm it is the venv Python | `Get-Command python \| Select-Object Source` | ✅ | Source path ends in `venv\Scripts\python.exe` |
| 4 | Install `requests` | `pip install requests` | ✅ | `Successfully installed certifi-2026.11.20 charset_normalizer-3.5.3 idna-3.21 requests-2.34.2 urllib3-2.8.0` |
| 5 | Run first API call | `python first_request.py` | ✅ | `200 octocat 8` |
| 6 | Save dependencies | `pip freeze > requirements.txt` | ✅ | `requirements.txt` exists in the project root |
| 7 | Compare `pip list` and `pip freeze` | both commands | ✅ | `pip list` shows installed packages in a readable table; `pip freeze` outputs `name==version` lines that `pip install -r requirements.txt` can reinstall from. |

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
PS C:\Users\Abu Hurairah\Desktop\Py_Projects> python first_request.py
200
octocat
8
```

| Line | Meaning |
|---|---|
| `200` | HTTP status code: the request succeeded |
| `octocat` | `login` field from the GitHub API response |
| `8` | `public_repos` field: number of public repositories |

## 5. Challenge exercise: GitHub user lookup with error handling

Requirement: call the API for my own username, print name, public repos and followers, and handle failure without crashing.

My version: `github_user.py` (write this yourself, then paste it here)

```python
import requests

def get_github_user(username):
    url = f"https://api.github.com/users/{username}"
    try:
        response = requests.get(url, timeout=10)
        # TODO 1: if response.status_code is 404, print a clear message and return
        # TODO 2: for any other bad status, call raise_for_status()
        data = response.json()
        # TODO 3: print name, public_repos, followers
    except requests.exceptions.ConnectionError:
        # TODO 4: message for "no internet"
        pass
    except requests.exceptions.Timeout:
        # TODO 5: message for "too slow"
        pass
    except requests.exceptions.RequestException as e:
        # TODO 6: any other requests error
        pass

username = input("GitHub username: ")
get_github_user(username)
```

| Test | Expected | My result |
|---|---|---|
| Valid username | Name, repos, followers printed | `Name: ..., Repos: ..., Followers: ...` |
| Username that does not exist | Clear message for a 404 | `User not found.` |
| Internet turned off | Clear message, no traceback | `No internet connection.` |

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

### Problem 4: VS Code auto-run failed on a path with a space

| | |
|---|---|
| **Error** | `The term '/c:/Users/Abu' is not recognized as the name of a cmdlet, function, script file, or operable program` |
| **Cause** | My folder path contains a space (`Abu Hurairah`). VS Code ran the venv Python path without quotes. |
| **Fix** | The earlier `pip install requests` had already succeeded, so I ignored the red error and checked with `python -c "import requests; print(requests.__version__)"`. For manual runs: `& "C:\...\python.exe" ...` |
| **Avoid next time** | Use a project folder without spaces, such as `C:\dev\ai-sprint`. |

### Problem 5: `git` not recognized

| | |
|---|---|
| **Error** | `The term 'git' is not recognized as the name of a cmdlet, function, script file, or operable program` |
| **Cause** | Git for Windows is not installed, or not on PATH |
| **Fix** | `winget install --id Git.Git -e --source winget`, then restart VS Code and run `git --version` |
| **Avoid next time** | Check `git --version` before the first repo step |

## 7. What I learned

| Question | My answer (write in your own words) |
|---|---|
| What is `requests`? | A popular Python library for making HTTP requests (such as GET and POST) to web APIs and websites. |
| What does `requirements.txt` store? | A simple text list of the Python packages your project needs. |
| `pip list` vs `pip freeze` | `pip list` shows installed packages for you to read; `pip freeze` lists exact versions for saving or sharing. |
| What does activate change? | It switches your terminal to use your project's Python and packages instead of the computer's main Python. |
| What is `uv`, and why did I not use it for P1? | `uv` is a faster tool for managing Python packages and environments. I tried `uv add requests` and it failed because my folder had no `pyproject.toml`, so I used `venv` + `pip` to keep one tool per project. |
| What happens when I delete the venv folder? | It erases the project's installed packages, while the code and `requirements.txt` remain safe. |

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

`Day P1 | 8 Hours | partly | github_user.py (section 5) not written or tested yet`

## 11. Next step

Write `github_user.py` myself, run the three tests in section 5, paste the code and results here, then commit this log and start P2.
