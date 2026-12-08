# P2 Study Notes: Git & GitHub Basics

**Source plan:** AI_Roadmap_Study_Timetable_Client_Focused.xlsx, Pre-Work P2 (rows 3 and 4)
**Goal of these notes:** give you enough understanding to answer Q1-Q15 in `P2_Git_GitHub_Basics_Answers.md` in your own words, and to finish the hands-on task.
**Platform:** Windows, PowerShell. Free tools only.

> How to use: read a section, then close it and explain it out loud or in the answer sheet without looking. If you can't, re-read. Type every command yourself; do not paste.

---

## 0. Time plan for the 4 hours

| Time | Do | Sections |
|---|---|---|
| 0:00-0:20 | Setup and mental model | 1, 2 |
| 0:20-1:10 | Core commands, commit messages | 3, 4 |
| 1:10-1:50 | .gitignore, secrets | 5, 6 |
| 1:50-2:30 | Branches, merge, conflicts | 7, 8 |
| 2:30-3:10 | Remotes, GitHub, pull requests | 9, 10 |
| 3:10-4:00 | README, answer-sheet check | 11, 14 |

The XLSX splits the day into 2 h learn and 2 h practice. Learn by doing: read a section, then run its commands in your `git-practice` folder straight away.

---

## 1. The mental model

### 1.1 Git vs GitHub

| | Git | GitHub |
|---|---|---|
| What | A program on your computer that records the history of your files | A website that hosts Git repositories online |
| Works offline? | Yes, fully | No |
| Made by | Linus Torvalds (2005) | A company (owned by Microsoft) |
| Analogy | The save-history engine | A shared cloud folder for that history, plus extras (pull requests, issues, Actions) |

Other hosts exist (GitLab, Bitbucket). They also use Git. That is the point: Git is the tool, GitHub is one place to host and share it.

**Why you need it for this sprint:** every day ends with a committed deliverable on GitHub. Clients and employers read your repo as proof of work.

### 1.2 Key words (define each once)

- **Repository (repo):** a project folder that Git tracks. The history lives in a hidden `.git` folder inside it.
- **Commit:** a saved snapshot of your tracked files, with a message, author and time. Each has a unique ID (hash).
- **Branch:** a movable label pointing to a commit. Lets you work on something separately.
- **Remote:** a copy of the repo somewhere else (e.g. on GitHub). The default name is `origin`.
- **HEAD:** a pointer to "where you are now" (usually the tip of your current branch).

### 1.3 The three areas

```
 Working directory        Staging area (index)        Repository (.git)
 -------------------      --------------------        -----------------
 Your actual files        "Next commit" waiting       Permanent history
 on disk. You edit        room. You choose what       of commits.
 them here.               goes in.

        ---- git add ---->                ---- git commit ---->
        <--- git restore --staged ---
```

Think about it like a photo shoot:
- Working directory = the room as it is now.
- Staging = you arrange only the things you want in the photo.
- Commit = you press the shutter. The photo is stored.

**Why two steps?** It lets you commit only related changes together, even if you edited many files. One commit = one logical change.

### 1.4 File states

| State | Meaning | How it shows in `git status` |
|---|---|---|
| Untracked | Git has never seen this file | "Untracked files" |
| Modified | Tracked file changed, not staged | "Changes not staged for commit" |
| Staged | Marked for the next commit | "Changes to be committed" |
| Committed | Safely stored in history | Not listed (clean) |
| Ignored | Matched by `.gitignore` | Not listed at all |

---

## 2. Setup check on Windows

### 2.1 Is Git installed?

```powershell
git --version
```

If the command is not found, install Git for Windows from https://git-scm.com/download/win (accept defaults; it includes Git Credential Manager for GitHub login). Close and reopen PowerShell after installing.

### 2.2 Tell Git who you are (once per computer)

```powershell
git config --global user.name "Muhammad Nadeem"
git config --global user.email "your-github-email@example.com"
git config --global init.defaultBranch main
git config --global --list
```

- The email should match one on your GitHub account so commits are linked to your profile. GitHub also offers a private "noreply" email in Settings > Emails if you do not want your real email in public commits.
- If you skip this you get: `Author identity unknown`.

### 2.3 Authenticate with GitHub

GitHub no longer accepts your account password for Git over HTTPS. Two easy options:

1. **Git Credential Manager (comes with Git for Windows):** the first `git push` opens a browser window to sign in. Nothing to configure.
2. **GitHub CLI (optional):** `winget install GitHub.cli`, then `gh auth login`.

Never paste a token or password into chat, notes or code.

### 2.4 Cheap habit: open VS Code in the folder

```powershell
code .
```

The Source Control icon (left bar) shows the same status and diffs as the command line. Use the terminal for learning, VS Code to look.

---

## 3. Core commands

### 3.1 Start a repo

```powershell
mkdir git-practice
cd git-practice
git init -b main
```

`git init` creates the hidden `.git` folder. Now this folder is a repo.

`git clone <url>` is the other way to start: it downloads an existing repo, including all history, and sets `origin` for you.

### 3.2 The daily loop

```powershell
git status              # what changed? what is staged?
git add README.md       # stage one file
git add .               # stage everything changed in this folder (check status first!)
git commit -m "Add README with project goal"
git log --oneline       # compact history
```

**Reading `git status` before every `git add .` is the habit that stops secrets being committed.**

### 3.3 Useful variations

| Command | What it does |
|---|---|
| `git diff` | Shows unstaged changes (line by line) |
| `git diff --staged` | Shows what is staged and will be committed |
| `git log --oneline --graph --all` | Compact history with branch shape |
| `git log -3` | Last 3 commits with details |
| `git show` | Details of the latest commit |
| `git restore <file>` | Throw away unstaged changes in a file (cannot be undone) |
| `git restore --staged <file>` | Unstage a file but keep your edits |
| `git commit --amend -m "new msg"` | Fix the last commit message (only before you push) |

### 3.4 Exercise (type it yourself)

1. Create `README.md` with one line. Run `git status`. What state is it in?
2. `git add README.md`, then `git status` again. What changed?
3. Commit it. Run `git log --oneline`. What do you see?
4. Edit the file, run `git diff`, then stage and run `git diff --staged`. Notice the difference.

---

## 4. Good commit messages

Rules that work:

1. **Start with a verb in the imperative:** "Add", "Fix", "Remove", "Update". Read it as "If applied, this commit will ___".
2. **Keep the first line short:** about 50-70 characters.
3. **Say what changed and why it matters**, not "stuff".
4. **One logical change per commit.**

| Style | Example |
|---|---|
| Good | `Add .gitignore to exclude .env and venv` |
| Good | `Fix crash when JSON file is empty` |
| Bad | `update` |
| Bad | `fixed some things lol` |
| Bad | `final final v2` |

Why bad ones hurt: in 3 weeks you (and a client reading your repo) cannot tell what happened, and you cannot find which commit broke something.

**Your exercise:** write 2 good messages and 1 bad one for this sprint's `clientdesk` repo (Q6). Think of real changes, like adding tests or fixing a bug.

---

## 5. `.gitignore`

### 5.1 What it is

A plain text file in your repo that lists patterns of files Git should **not** track or show as untracked. One pattern per line.

### 5.2 Why it matters for your AI projects

| Ignore this | Why |
|---|---|
| `.env` | Holds API keys and secrets |
| `venv/`, `.venv/` | Rebuildable from `requirements.txt`; huge; machine-specific |
| `__pycache__/`, `*.pyc` | Auto-generated by Python |
| `.pytest_cache/`, `.ruff_cache/` | Tool caches |
| `*.log` | Can leak data |
| `data/private/`, student or client data | Privacy. Your plan says keep student and client data out of public repos |

### 5.3 Starter file for Python projects

```
# Secrets
.env
.env.*
!.env.example

# Python
venv/
.venv/
__pycache__/
*.pyc

# Tools
.pytest_cache/
.ruff_cache/

# Editor / OS
.vscode/
.DS_Store
Thumbs.db
```

Pattern basics: `#` is a comment, `folder/` ignores a folder, `*.log` is a wildcard, `!name` means "do not ignore this" (an exception).

### 5.4 Windows PowerShell trap (important)

In Windows PowerShell 5.1, this can silently break your file:

```powershell
echo ".env" > .gitignore      # BAD: may save as UTF-16, Git cannot read it
```

Use one of these instead:

```powershell
Set-Content -Path .gitignore -Value ".env" -Encoding ascii
```

or create `.gitignore` in VS Code (File > New File), which saves UTF-8. If `.env` still shows in `git status`, check the encoding first.

### 5.5 Check that it works

```powershell
Set-Content -Path .env -Value "API_KEY=fake-not-a-real-key" -Encoding ascii
git status                      # .env should NOT be listed
git check-ignore -v .env        # shows which rule is ignoring it
```

### 5.6 The tracked-file gotcha (relates to Q8)

`.gitignore` only affects files Git is **not already tracking**. If a file was already committed, adding it to `.gitignore` later does not remove it. Make a prediction, then test it:

1. Create `test-secret.txt`, `git add` and commit it.
2. Add `test-secret.txt` to `.gitignore`.
3. Edit `test-secret.txt` and run `git status`. What do you see?
4. Look up `git rm --cached` to see how to stop tracking a file while keeping it on disk.

Also remember: even after you stop tracking a file, **it still exists in old commits**. This is why prevention (ignore first) matters, and why Section 6 matters.

---

## 6. Secrets: never commit them

### 6.1 Safe pattern

- Real keys live in `.env` (ignored).
- A harmless template `.env.example` is committed, with fake placeholders:

```
OPENAI_API_KEY=your-key-here
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
```

- Code loads values from the environment (you meet `python-dotenv` on P3).
- Set hard spending caps on any LLM account (the plan does this on P3).

### 6.2 Before every push (30-second check)

```powershell
git status
git diff --staged
git log --stat -1
```

Look for `.env`, keys, tokens, CSV files with real names, workflow exports with credential IDs.

### 6.3 If you committed a secret (think through order; Q9)

Key ideas, not a script to copy:

1. **Treat the key as compromised the moment it was pushed.** Bots scan public repos within minutes.
2. **The first action is on the provider's side** (revoke or rotate the key in the dashboard), not in Git.
3. **Deleting the file in a new commit does not remove it from history.** Anyone can open the older commit.
4. History can be rewritten (tools like `git filter-repo` or BFG), but that is cleanup, and it never replaces step 2.
5. Check usage/billing on the provider for anything you did not do.
6. Fix the cause: add to `.gitignore`, add `.env.example`.
7. GitHub has "secret scanning" and "push protection" that can block or warn on known key formats. Useful, but not something to rely on.

Your answer should have an **order** and explain **why** the first step is first.

---

## 7. Branches and merging

### 7.1 What a branch is

A branch is a lightweight pointer to a commit. Creating one is instant and free. Your history is a chain of commits; each branch label points to one commit in the chain, and moves forward as you commit.

```
main:     A --- B --- C
                       \
feature:                D --- E
```

### 7.2 Why use feature branches

- `main` stays working and clean (the version a client could run).
- You can experiment without fear. If it fails, delete the branch.
- It matches how teams work: branch, push, pull request, review, merge.
- Several things can be developed in parallel.

### 7.3 Commands

```powershell
git branch                          # list branches (* = current)
git switch -c feature/add-greeting  # create AND switch
git switch main                     # go back
git merge feature/add-greeting      # bring that branch into the current branch
git branch -d feature/add-greeting  # delete after merging
```

`git switch` is the modern command for changing branches. `git checkout` does the same plus other jobs, which is why it confuses beginners. Both work.

### 7.4 Two kinds of merge (Q11)

**Fast-forward:** `main` has no new commits since you branched. Git just moves the `main` label forward. No new commit is created. History stays a straight line.

```
before:   main:  A - B        feature: A - B - C - D
after:    main:  A - B - C - D   (label moved)
```

**Merge commit:** both `main` and the branch have new commits. Git creates a new commit with **two parents** to join them.

```
         C---D  (feature)
        /     \
  A---B---E----M  (main, M = merge commit)
```

You can force a merge commit even when fast-forward is possible: `git merge --no-ff <branch>`.

**To see each in practice:**
- Fast-forward: branch, commit on branch, switch to `main` (without committing on main), merge.
- Merge commit: branch, commit on branch, switch to `main`, make a different commit on `main`, then merge.

Then run `git log --oneline --graph --all` and compare.

---

## 8. Merge conflicts

### 8.1 What causes them

Both branches changed **the same lines** of the same file (or one deleted what the other edited), so Git cannot decide which version wins.

### 8.2 What it looks like

```
<<<<<<< HEAD
print("Hello from main")
=======
print("Hello from feature")
>>>>>>> feature/add-greeting
```

- Between `<<<<<<< HEAD` and `=======` is **your current branch's** version.
- Between `=======` and `>>>>>>>` is **the incoming branch's** version.

### 8.3 How to resolve

1. `git status` lists "both modified" files.
2. Open the file. Decide the final text (keep one, keep both, or write a new line).
3. **Delete all three marker lines** (`<<<<<<<`, `=======`, `>>>>>>>`).
4. `git add <file>`
5. `git commit` (Git pre-fills a merge message).

To cancel the merge and go back: `git merge --abort`.

### 8.4 Stretch exercise (create one on purpose)

1. On `main`, create `hello.py` with `print("hello")` and commit.
2. Create branch `feature/a`, change that line to `print("hello A")`, commit.
3. Go back to `main`, change the same line to `print("hello main")`, commit.
4. `git merge feature/a`. Resolve the conflict.

VS Code shows buttons "Accept Current / Accept Incoming / Accept Both". Use them once, but also edit by hand once so you understand the markers.

---

## 9. Remotes: origin, push, pull, fetch, clone

### 9.1 Origin

`origin` is just the default **nickname** for the remote URL (usually your GitHub repo). It is not special; it is a shortcut so you do not type the URL each time.

```powershell
git remote add origin https://github.com/<your-username>/git-practice.git
git remote -v
```

### 9.2 The four verbs

| Command | Direction | What it does |
|---|---|---|
| `git clone <url>` | Remote to local | Downloads the whole repo and history, sets `origin`. Done once. |
| `git fetch` | Remote to local | Downloads new commits but does **not** change your files or branch |
| `git pull` | Remote to local | `fetch` + merge into your current branch |
| `git push` | Local to remote | Uploads your commits to the remote branch |

### 9.3 First push

```powershell
git push -u origin main
```

`-u` links your local `main` to `origin/main`, so later you can just type `git push` and `git pull`.

### 9.4 Create the GitHub repo correctly

On github.com: New repository. Name `git-practice`, **Public**. Leave "Add a README", ".gitignore" and "license" **unchecked** if you already have a local repo with commits. If you tick them, GitHub makes its own first commit and your push fails (or needs `--allow-unrelated-histories`).

---

## 10. Pull requests (PRs)

### 10.1 What a PR is

A PR is a **request on GitHub** to merge one branch into another. It shows the diff, lets people comment and review, and (later in this sprint) can run automated tests (CI) before merging. The merge itself still happens, but through a reviewed, recorded step.

**Compare with local `git merge`:** a local merge just happens, silently. A PR adds discussion, review, a visible record, a place for checks, and a safe "merge" button on the web.

### 10.2 Flow to practise

```powershell
git switch -c feature/pr-demo
# edit something, e.g. add a line to README.md
git add README.md
git commit -m "Add usage section to README"
git push -u origin feature/pr-demo
```

Then on GitHub:

1. A yellow banner appears: "Compare & pull request". Click it.
2. Base: `main`. Compare: `feature/pr-demo`.
3. Write a title and a short description (what and why).
4. Create pull request, review the "Files changed" tab, then **Merge pull request**.
5. Optionally "Delete branch".

Back locally:

```powershell
git switch main
git pull
git branch -d feature/pr-demo
git log --oneline --graph --all
```

### 10.3 Merge options you will see (just know they exist)

- **Create a merge commit:** keeps everything, adds a merge commit.
- **Squash and merge:** combines all the branch's commits into one.
- **Rebase and merge:** replays commits onto main for a straight line.

Any is fine for today. Use the default.

---

## 11. README for `git-practice`

A README is the front page of the repo. For real projects (Project 1) it is part of your "never cut" deliverables, so practise now. Sections to consider:

1. **Title and one-line description:** what is this?
2. **Why it exists / purpose**
3. **How to run / set up:** exact commands
4. **Usage or example:** a sample input and output
5. **Project structure or tech used**
6. **Notes on secrets:** "copy `.env.example` to `.env`"
7. **Status / next steps**, and optionally license and contact

Pick the 5 that fit and explain why a reader needs each. Write it in Markdown (`#` headings, backticks for code).

---

## 12. Guided practice lab (matches the XLSX task)

**Task from the plan:** repo `git-practice`, 5+ commits, a feature branch merged, pushed to GitHub, a PR opened and merged, `.gitignore` excludes `.env`.

```powershell
# 1. Setup
cd $HOME\Documents
mkdir git-practice
cd git-practice
git init -b main

# 2. Commit 1: README
Set-Content README.md "# git-practice"
git add README.md
git commit -m "Add README"

# 3. Commit 2: .gitignore, then prove .env is ignored
Set-Content .gitignore ".env" -Encoding ascii
git add .gitignore
git commit -m "Add .gitignore to exclude .env"
Set-Content .env "API_KEY=fake-not-a-real-key" -Encoding ascii
git status
git check-ignore -v .env

# 4. Commits 3-4: a small Python file
Set-Content hello.py 'print("hello")'
git add hello.py
git commit -m "Add hello.py"
Add-Content hello.py 'print("second line")'
git add hello.py
git commit -m "Print a second line"

# 5. Feature branch + commit 5, then merge
git switch -c feature/add-greeting
Add-Content hello.py 'print("greeting from feature branch")'
git add hello.py
git commit -m "Add greeting from feature branch"
git switch main
git merge feature/add-greeting
git log --oneline --graph --all
```

Now publish:

```powershell
# 6. Create an EMPTY public repo on github.com first, then:
git remote add origin https://github.com/<your-username>/git-practice.git
git push -u origin main
```

Then do the PR flow from Section 10.2, and (stretch) the conflict exercise from Section 8.4.

**Final checks before you call it done:**

```powershell
git log --oneline                 # 5+ commits?
git rev-list --count HEAD         # exact count
git status                        # clean, .env not listed
git branch -a                     # see local and remote branches
```

And on GitHub, open the repo in a private browser window or logged-out to confirm it is public and that **`.env` is not in the file list**.

---

## 13. Common errors on Windows and what they mean

| Error | Likely cause | Direction to fix |
|---|---|---|
| `git is not recognized` | Git not installed or terminal not restarted | Install Git for Windows, reopen PowerShell |
| `fatal: not a git repository` | You are in the wrong folder | `cd` into the repo; check with `git status` |
| `Author identity unknown` | `user.name`/`user.email` not set | Section 2.2 |
| `.env` still shows in `git status` | `.gitignore` encoding wrong, wrong spelling/location, or file already tracked | Re-create `.gitignore` as ASCII/UTF-8; see 5.4 and 5.6 |
| `src refspec main does not match any` | No commits yet, or branch is named `master` | Make a commit; check `git branch` |
| `failed to push some refs` / `rejected (fetch first)` | Remote has commits you do not have (e.g. GitHub README) | `git pull` first; read the message; avoid ticking README at repo creation |
| `refusing to merge unrelated histories` | Two repos with separate first commits | Understand why; fix repo creation steps (9.4) |
| `remote origin already exists` | You added it twice | `git remote -v`; use `git remote set-url origin <url>` |
| `LF will be replaced by CRLF` warning | Windows line-ending conversion | Harmless warning for now |
| `detached HEAD` | You checked out a commit, not a branch | `git switch main` |
| Merge stops with conflict markers | Conflict | Section 8.3 |
| Push asks for password and fails | Password login is not supported | Use browser sign-in via Credential Manager or `gh auth login` |

When something fails: read the **whole** message. Git usually tells you the next command to try.

---

## 14. Question map: where to learn each answer

Use this to fill `P2_Git_GitHub_Basics_Answers.md`. These are pointers to what a strong answer should **cover**, not the wording.

| Q | Topic | Read | Your answer should include |
|---|---|---|---|
| 1 | Git vs GitHub | 1.1 | Tool vs service; local vs online; one example of another host |
| 2 | Three areas | 1.3 | What each holds and which command moves files between them |
| 3 | add vs commit | 1.3, 3.2 | What each does; why separating them is useful |
| 4 | status | 1.4, 3.2 | What it reports; the states you actually saw in practice |
| 5 | Short log | 3.3 | The exact command you ran and what the output looked like |
| 6 | Commit messages | 4 | 2 good, 1 bad, with a reason tied to future readers |
| 7 | .gitignore | 5.1-5.3 | What it is; 3 or more things an AI project should ignore and why |
| 8 | Already-tracked file | 5.6 | Your prediction, then your real test result |
| 9 | Leaked key steps | 6.3 | Ordered steps; first step and why; why deleting is not enough |
| 10 | Branch | 7.1-7.2 | Pointer idea; 2 reasons for feature branches |
| 11 | ff vs merge commit | 7.4 | Difference; which one you got; why |
| 12 | Conflicts | 8.1-8.2 | Cause; what markers look like and mean |
| 13 | clone/fetch/pull/push/origin | 9 | One line each; pull = fetch + merge; origin is a name |
| 14 | Pull request | 10.1 | What it is; what it adds over a local merge |
| 15 | README sections | 11 | 5 sections with a reason a reader needs each |

**Self-test before writing:** can you explain Q2, Q7, Q9, Q11 and Q13 without looking? Those are the ones people most often get wrong.

---

## 15. Cheat sheet

```powershell
# Setup
git config --global user.name "Name"
git config --global user.email "email"

# Start
git init -b main
git clone <url>

# Daily loop
git status
git add <file>            # or: git add .
git commit -m "message"
git log --oneline

# Look
git diff
git diff --staged
git log --oneline --graph --all

# Undo (careful)
git restore <file>
git restore --staged <file>
git commit --amend -m "new message"

# Branches
git branch
git switch -c <name>
git switch <name>
git merge <name>
git branch -d <name>

# Remote
git remote add origin <url>
git remote -v
git push -u origin main
git pull
git fetch

# Ignore checks
git check-ignore -v <file>
git rm --cached <file>
```

---

## 16. Glossary

| Term | Plain meaning |
|---|---|
| Repository | Project folder tracked by Git |
| Commit | A saved snapshot with a message |
| Hash | Unique ID of a commit |
| Staging area / index | Waiting room for the next commit |
| Branch | Movable label for a line of commits |
| HEAD | Where you are now |
| Merge | Combine histories of two branches |
| Fast-forward | Merge that only moves a label forward |
| Conflict | Same lines changed in two places |
| Remote | Copy of the repo hosted elsewhere |
| Origin | Default nickname of the main remote |
| Clone | Download a repo with all history |
| Fetch | Download new commits without changing your files |
| Pull | Fetch + merge |
| Push | Upload your commits |
| Pull request | GitHub request to merge a branch, with review |
| `.gitignore` | List of files Git should not track |
| README | Front-page documentation of a repo |

---

## 17. Resources (free)

- Pro Git book, chapters 1-3: https://git-scm.com/book
- GitHub Skills (hands-on courses): https://skills.github.com
- GitHub "Hello World" guide: https://docs.github.com/en/get-started/start-your-journey/hello-world
- Git cheat sheet (from GitHub Docs): search "GitHub Git cheat sheet"
- Video option: search "Git and GitHub for beginners crash course" and pick a recent, highly viewed one. Code along; do not just watch.

---

## 18. Rules from your plan that apply today

- **Never commit** API keys, `.env` files or credentials. Public repos with leaked secrets hurt applications.
- Keep student data and client data out of public repos.
- Stuck rule: 45 minutes, write the exact error and what you tried, search, then ask. Still stuck after 30 more minutes, skip and return on the review day.
- Day ends with a committed deliverable on GitHub: here, the public `git-practice` repo.
