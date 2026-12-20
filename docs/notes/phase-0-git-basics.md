# Learning Note — Phase 0: Git Basics

**Date:** 20 Dec 2026
**Phase:** 0 (repository setup)

## 1. Key Concepts

### Git's three areas

| Area | What it is | Command that moves changes into it |
|---|---|---|
| Working directory | The actual files on disk | (you edit files) |
| Staging area (index) | A draft of the next commit | `git add` |
| Repository (`.git` folder) | Every commit, stored permanently | `git commit` |

### Commits, hashes and branches

- A **commit** is a snapshot of all tracked files, plus author, date, message and a pointer to its **parent** commit.
- The **commit hash** (e.g. `a148626`) is a SHA hash calculated from all of that, including the parent's hash. Change anything and the hash changes.
- A **branch** is a pointer: a small file holding one commit hash. **HEAD** points to the branch you are on.

### Remotes

- Git is **distributed**: every clone holds the full history. GitHub is another copy with collaboration features (pull requests, issues, Actions).
- A **remote** is a saved name for another copy's URL. `origin` is only a convention.
- `origin/main` is a **remote-tracking branch**: your local record of where `main` was on GitHub the last time you talked to it.

### What to commit and what not to

Commit the **recipe**, not the **output**.

| Don't commit | What it is | How it comes back | Recipe that is committed |
|---|---|---|---|
| `bin/`, `obj/` | Build output (compiled DLLs, intermediate files) | `dotnet build` | `.csproj`, `.sln`, source code |
| NuGet packages | Backend dependencies | `dotnet restore` (also runs automatically on build) | `PackageReference` entries in `.csproj` |
| `node_modules/` | Frontend dependencies | `npm install` or `npm ci` | `package.json`, `package-lock.json` |
| `.vs/` | Visual Studio's personal state | Recreated by Visual Studio | — |
| `.env`, secrets | Passwords, keys, connection strings | Each developer or server sets its own | `.env.example` with fake values |

Reasons: the output is regenerable, large, machine-specific, and causes constant merge conflicts.

### Line endings

- Windows uses CRLF, Linux and macOS use LF. GitHub Actions and Azure build on Linux.
- `.gitattributes` with `* text=auto` stores LF in the repo and converts on checkout. It is committed, so every clone behaves the same, unlike the per-machine `core.autocrlf` setting.
- Images are marked `binary` so Git never converts or text-diffs them.

### Conventional Commits

| Type | Use for |
|---|---|
| `feat:` | A new feature |
| `fix:` | A bug fix |
| `docs:` | Documentation only |
| `chore:` | Setup, config, tooling (no production code) |
| `refactor:` | Code change that neither fixes a bug nor adds a feature |
| `test:` | Adding or changing tests |

One commit = one logical change.

## 2. Commands Used

| Command | What it does |
|---|---|
| `git config --global user.name / user.email` | Sets who commits are credited to. The email must match the GitHub account. |
| `git config --global init.defaultBranch main` | New repos start on `main` |
| `git init` | Creates the `.git` folder, which is the repository |
| `dotnet new gitignore` | Generates the standard Visual Studio `.gitignore` |
| `git status` | Shows untracked, modified and staged files |
| `git add <files>` | Stages the current content of the files |
| `git commit -m "..."` | Saves the staged snapshot as a commit |
| `git log --oneline` | Short commit history |
| `git ls-files` | Lists the files Git is tracking |
| `git remote add origin <url>` | Saves the GitHub URL as `origin` |
| `git remote -v` | Lists remotes and their URLs |
| `git push -u origin main` | Pushes `main` and sets its upstream |

## 3. Interview Questions

**Q1. What is the staging area, and why does Git have it?**
The staging area holds a snapshot of the exact file content at the moment of `git add`. If you edit the file again afterwards, the new edit is *not* staged until you add it again. It exists so you can choose exactly what goes into a commit: some files but not others, or even part of a file (`git add -p`). That lets every commit hold one logical change even when your working directory has several changes in progress.

**Q2. Why don't you commit `bin/`, `obj/` and `node_modules/`? How does another developer get them back?**
`bin/` and `obj/` are build output, not dependencies; `node_modules/` holds dependencies. All three are regenerable, large, machine-specific and cause merge conflicts. You commit the recipe instead: the `.csproj` (with its package references) and `package-lock.json`. Another developer runs `dotnet build` (which restores NuGet packages first) and `npm install` / `npm ci`.

**Q3. If you edit the message of an old commit, what happens to the hashes?**
Its hash changes, because the hash is calculated from the commit's content, including its message. Every later commit stores its parent's hash, so all of their hashes change too: it becomes a new chain. That's why you never rewrite history (amend, rebase, force push) on a branch others have already pulled: their commits still point to the old hashes.

**Q4. What is the difference between `git fetch` and `git pull`?**
`git fetch` downloads new commits from the remote and updates remote-tracking branches like `origin/main`, without touching your local branches or working files. It is always safe. `git pull` is `git fetch` followed by a merge (or a rebase, if configured) into your **current** branch, whichever branch that is.

**Q5. What does `-u` do in `git push -u origin main`, and why is it needed only once?**
It sets the upstream: it links local `main` to `origin/main` and saves that in `.git/config`. After that, a plain `git push` or `git pull` knows where to go, and `git status` shows whether you are ahead of or behind the remote. The setting is saved, so it's needed only on the first push of a branch.

**Q6. What is a branch in Git?**
A movable pointer to a commit: a small file holding one commit hash. Creating a branch is instant and costs almost nothing, which is why Git encourages feature branches.

**Q7. Why must the repo on GitHub be created empty when you already have a local repo?**
If GitHub creates its own first commit (README, license), the local and remote repos have unrelated histories with no common commit, and the push is rejected.

## 4. Mistakes to Avoid

- Calling `bin/` and `obj/` "dependencies". They are build output.
- Saying `git pull` merges "into main". It merges into the current branch.
- Initializing the GitHub repo with a README when a local repo already exists.
- Keeping the project in a OneDrive-synced folder (file locks in `bin/`, `obj/`, `node_modules/`).
