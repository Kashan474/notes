# Day P2: Git & GitHub Basics (Answer Sheet)

**Date:** Saturday, 5 Dec 2026 (P1 start 4 Dec + 1)
**Source:** AI_Roadmap_Study_Timetable_Client_Focused.xlsx, Timetable rows 3 and 4
**Total time:** 4 h (09:00-11:00 learn, 11:00-14:00 practice)


---

## Status line (fill at the end of the day)

`Day P2 | 5 hours | partly | blocker: Difficulty understanding merge conflicts`

---

## Block 1: Learn (09:00-11:00)

**Resources:** Pro Git book ch. 1-3, GitHub Skills (free courses), one "Git and GitHub for beginners" crash course.

**Done when:** notes written; practice committed or saved.

### Part A: Core ideas

**Q1. Git vs GitHub: what is the difference? (2-3 sentences)**

My answer:

``` 
Git:
It is a program on your computer that records the history of your files. It is a the save-history engine. Git is a tool

GitHub:
It is a website that hosts your respositories online. It is a shared cloud folder for that history, plus extras.
GitHub is one place to host and share it.
```

**Q2. Name the three areas a file moves through in Git (working directory, staging area, repository). What lives in each?**

My answer:

```
Working Directory: Your actual files on the disk. You can edit them. The room as it is now.
Stagging Area (Index)s: "Next Commit" waiting room. You choose what goes in. you arrange only the things you want in the photo.
Reposity (.git) : Permanent history of git. you press the shutter. The photo is stored
```

**Q3. What does `git add` do? What does `git commit` do? Why are they two steps?**

My answer:

```
git add: It add the changes but waiting to commit
git commit: Your stored the file with changes approved with commit notes.
```

**Q4. What does `git status` tell you? List the file states you saw (untracked, modified, staged, ...).**

My answer:

Git Status shows the current status of the file on which we working.

| State | Meaning | How it shows in `git status` |
|---|---|---|
| Untracked | Git has never seen this file | "Untracked files" |
| Modified | Tracked file changed, not staged | "Changes not staged for commit" |
| Staged | Marked for the next commit | "Changes to be committed" |
| Committed | Safely stored in history | Not listed (clean) |
| Ignored | Matched by `.gitignore` | Not listed at all |



**Q5. Which command shows a short, one-line-per-commit history? (Write the command you tested.)**

My answer:

```
git log --oneline
```

**Q6. Commit messages: write 2 good examples and 1 bad example for a change you might make in this project. Say why the bad one is bad.**

My answer:

```
Good 1: git commit -m "new file created"
Good 2: git commit -m "after updating the button element in html file"
Bad: git commit -m "updated"
Why bad: Incomplete details are provided.
```

### Part B: .gitignore and secrets

**Q7. What is `.gitignore` and why does it matter for an AI project?**

My answer:

```
.gitignore: It is a file in the Git, that tells the git to not store the files / types of files on the Git.
All the files which we don't want to commit, we write the file names or type of files in .gitignore file like "*txt" etc.
All Secret, credentials files are to keep in .gitignore file.
```

**Q8. If a file is already committed and you then add it to `.gitignore`, does Git stop tracking it? What do you think happens, and how would you check?**

My answer (write your prediction first, then what you actually found):

```
Prediction: No. Adding an already committed file to .gitignore does not stop Git from tracking it.
What I found: Git continues tracking the file because it is already part of the repository.
```

**Q9. Security scenario: you push a public repo and then notice a `.env` file with an API key is in the commit. Write your steps in order. (Think: what is the FIRST thing to do, and is deleting the file enough?)**

My answer:

```
1. Revoke the API key immediately – Generate a new key because the old one is compromised.
2. Remove the .env file from the repository.
3. Add .env to `.gitignore – Prevent Git from tracking it again.
4. Remove .env from Git history – Permanently remove the exposed key from previous commits.
5. Push the cleaned history to GitHub.
6. Check for unauthorized API usage – Ensure nobody has misused the exposed key.
```

### Part C: Branches, merges, remotes

**Q10. What is a branch? Why use a feature branch instead of working on `main`?**

My answer:

```
Branch: A branch is a separate line of development in Git that allows you to work on changes without affecting the main code.

Why use a feature branch instead of main?
1. Keeps the main branch stable.
2. Allows you to develop new features separately.
3. Prevents unfinished code from affecting the main project.
4. Makes it easier to review and test changes before merging.
```

**Q11. What is the difference between a fast-forward merge and a merge commit? Which one did you get in your practice, and why?**

My answer:

```
1. Fast-forward merge:
- Moves the main branch pointer forward.
- No new merge commit is created.
- Happens when main has no new commits since the feature branch was created.
2. Merge commit:
- Creates a new commit to combine two branches.
- Happens when both branches have new commits.
Which one did I get in practice, and why?

I got a fast-forward merge because main had no new commits while I was working on my feature branch.
```

**Q12. What causes a merge conflict? What do the conflict markers look like in a file?**

My answer:

```
A merge conflict occurs when two branches make different changes to the same part of a file, and Git cannot automatically decide which change to keep.
```

**Q13. Explain in one line each: `clone`, `fetch`, `pull`, `push`. What is `origin`?**

My answer:

```
clone – Downloads a remote repository to your local computer for the first time.
fetch – Downloads the latest changes from a remote repository without merging them.
pull – Downloads and integrates changes from a remote repository into your current branch.
push – Uploads your local commits to a remote repository.
origin – The default name Git gives to the remote repository from which you cloned your project.
```

**Q14. What is a pull request? What does it give you that a local `git merge` does not?**

My answer:

```
Pull Request (PR): A pull request is a request to merge changes from one branch into another branch on GitHub.

What does it provide that local git merge does not?
1. Code Review – Others can review your code before merging.
2. Discussion – Team members can comment and suggest improvements.
3. Automated Testing – Run tests and checks before merging.
4. Approval – Require approval before merging changes.
```

**Q15. A README is the first thing a client sees. List the 5 sections you will put in the README of `git-practice`.**

My answer:

```
I would include these 5 sections in the git-practice README:
1. Project Title & Description – Project name and its purpose.
2. Features – What the project demonstrates.
3. Installation & Setup – Steps to clone and set up the project.
4. Usage – How to use the project with simple examples.
5. Git Concepts Practiced – Branching, merging, commits, pull requests, and .gitignore.
Remember: A good README explains what the project does, how to set it up, and what it demonstrates.
```

### Learning notes (anything else worth keeping)

```
Learning Notes – Git & GitHub
1. Commit regularly – Save changes with meaningful commit messages.
2. Use feature branches – Keep main stable while developing new features.
3. Use .gitignore – Prevent unnecessary or sensitive files from being tracked.
4. Never push API keys or passwords – Store secrets in .env and revoke exposed keys immediately.
5. Pull before pushing – Get the latest remote changes to avoid conflicts.
6. Resolve merge conflicts – Review both changes before committing.
7. Use Pull Requests – Review and test code before merging.
8. Write a good README – Help others understand and use your project.
Golden Rule: Keep your code organized, protect sensitive information, and maintain a clean Git history.
```

---

## Block 2: Hands-on practice (11:00-14:00)

**Task:** create repo `git-practice`; 5+ commits; a feature branch; merge it; push to GitHub; open and merge a pull request; add a `.gitignore` that excludes `.env`.

**Done when:** public GitHub repo with 5+ commits and one merged branch; `.env` is ignored.

### Setup checks

| Check | Result (yes/no) | Notes |
|---|---|---|
| Git installed (version?) | Yes| git version 2.56.1.windows.2|
| `user.name` and `user.email` configured | Yes| Configured|
| GitHub login works (browser / GitHub CLI / other?) | Browser| |
| VS Code opens the repo folder | Yes| |

Git version output:

```
git version 2.56.1.windows.2
```

### Practice checklist

Tick each box only when you have done it yourself.

- [x] Created local folder `git-practice` and ran `git init`
- [x] First commit made (README)
- [x] Created `.gitignore` containing `.env`
- [x] Created a fake `.env` file with a FAKE value (e.g. `API_KEY=fake123`) and confirmed `git status` does NOT list it
- [x] 5+ commits on `main` in total (count them at the end)
- [x] Created a feature branch (name: feature)
- [x] Made 1+ commits on the feature branch
- [x] Merged the branch (type: fast-forward / merge commit)
- [x] Created the GitHub repo (public) and added the remote
- [x] Pushed `main` to GitHub
- [x] Opened a pull request on GitHub (from a second branch)
- [x] Merged the pull request on GitHub
- [x] Ran `git pull` locally after merging the PR
- [x] (Stretch) Created a deliberate merge conflict and resolved it

### Command log

Paste the commands you ran, in order. One line per command with a short comment.

```powershell

# 1. Initialize local repository
git init

# 2. Add all files and create first commit
git add .
git commit -m "Add README and gitignore"

# 3. Verify .env is ignored
git status
git check-ignore -v .env

# 4. Make additional commits on main
git add .
git commit -m "Add Git basics"

git add .
git commit -m "Add branching notes"

git add .
git commit -m "Add merge notes"

git add .
git commit -m "Add GitHub notes"

# 5. Create and switch to feature branch
git checkout -b feature

# 6. Commit feature changes
git add .
git commit -m "Add feature"

# 7. Merge feature into main
git checkout main
git merge feature

# 8. Connect local repository to GitHub
git remote add origin https://github.com/USERNAME/git-practice.git

# 9. Push main to GitHub
git push -u origin main

# 10. Create second feature branch
git checkout -b feature-2

# 11. Commit and push second branch
git add .
git commit -m "Practice pull request"
git push -u origin feature-2

# 12. After merging PR on GitHub
git checkout main
git pull origin main

# 13. Verify repository status
git status
git log --oneline
```

### `git log` output (paste after all commits are done)

```
commit eaecea7c67040ac546f02c2f94f368e9fb6a4d36 (HEAD -> feature, origin/main, origin/feature, origin/HEAD, main)
Merge: 602ce31 3c7c3b2
Author: Muhammad Nadeem <kashan474@gmail.com>
Date:   Sun Dec 6 11:41:10 2026 +0500

    Button

commit 602ce31418efedd3c4bc8f403020612db5f9a019
Author: Muhammad Nadeem <kashan474@gmail.com>
Date:   Sun Dec 6 11:35:53 2026 +0500

    Button

commit 3c7c3b2f5f5ada9a1c503129b751c49e50d92952
Author: Muhammad Nadeem <kashan474@gmail.com>
Date:   Sun Dec 6 11:34:12 2026 +0500

    Alert

commit 3b4a76e78abc467a06175eb225cd88e5235237d3
Merge: 9739abb 761a7e0
Author: Muhammad Nadeem <kashan474@gmail.com>
Date:   Sun Dec 6 11:28:34 2026 +0500

    Merge pull request #1 from Kashan474/feature
    
    new feature line is added

commit 761a7e012c552af40e78806c23c13a69741e3174
Author: Muhammad Nadeem <kashan474@gmail.com>
Date:   Sun Dec 6 11:26:19 2026 +0500

    new feature line is add

commit 9739abb8e351853256fb8d6b2a13f4c181a8a2ea
Author: Muhammad Nadeem <kashan474@gmail.com>
Date:   Sun Dec 6 11:10:00 2026 +0500

:
    
    new feature line is added

commit 761a7e012c552af40e78806c23c13a69741e3174
Author: Muhammad Nadeem <kashan474@gmail.com>
Date:   Sun Dec 6 11:26:19 2026 +0500

    new feature line is add

commit 9739abb8e351853256fb8d6b2a13f4c181a8a2ea
Author: Muhammad Nadeem <kashan474@gmail.com>
Date:   Sun Dec 6 11:10:00 2026 +0500

    Three files are created in the project main folder
```

### `git status` output showing `.env` is ignored

```
On branch main
nothing to commit, working tree clean
```

### Proof of ignore: what command did you use to confirm `.env` is ignored by Git?

```
git check-ignore -v .env
```

---

## Evidence for the P2 check

| Done-when item | Evidence I will show | PASS / FAIL (coach fills) |
|---|---|---|
| Public repo `git-practice` exists | Repo link: https://github.com/Kashan474/git-practice.git | |
| 5+ commits | Pasted above | |
| One merged branch | feature | |
| Pull request opened and merged | PR link: | |
| `.env` is ignored | `git status` output + `.gitignore` content | |
| Notes written | Q1-Q15 filled above | |

**Repo link:** `https://github.com/Kashan474/git-practice.git`

**PR link:** `https://github.com/Kashan474/git-practice/compare`

**Self-check: no secrets in the repo?** (yes/no, and how I checked)

```
I have checked, there is no secret or password.
```

---

## Stuck / debug log

Use one block per problem. Fill only if something went wrong.

```
Exact command:git checkout "main"
Exact error (copy-paste, redact secrets):fatal: a branch named 'main' already exists
What I tried:git branch "main"
What fixed it (or "still stuck"):Went with right command
How I avoid it next time: By using command cheatsheet
```

---

## End-of-day review

**What I understood well:**

```
What I understood well:
1. Basic Git and GitHub concepts: clone, pull, push, and origin.
2. How to create and work with feature branches.
3. Difference between fast-forward merge and merge commit.
4. How merge conflicts occur and how to resolve them.
5. How .gitignore works and why committed files remain tracked.
6. How to protect API keys and sensitive information.
7. Purpose of Pull Requests and code reviews.
8. How to write a useful README file for a project.
```

**What is still shaky:**

```
What is still shaky:
1. Understanding and resolving complex merge conflicts.
2. Difference between git fetch and git pull in practical situations.
3. Removing accidentally committed sensitive files from Git history.
4. Understanding when Git uses fast-forward merge versus merge commit.
5. Creating and managing Pull Requests on GitHub confidently.
```

**One thing I will do differently tomorrow:**

```
I will practice Git commands hands-on instead of only reading notes, especially branching, merging, resolving conflicts, and creating Pull Requests on GitHub.
```



---

## Final commit for the day

- [x] This answer sheet saved (suggested name: `notes/P2_git_github.md` in a notes repo, or keep local)
- [x] `git-practice` pushed and public
- [x] Status line filled at the top
