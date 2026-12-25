# Learning Note — Phase 1: Branch Workflow and Backend Solution

**Dates:** 22–25 Dec 2026
**Phase:** 1, Parts 1 and 2 (Part 3, EF Core, will be added to this note)

## 1. Key Concepts

### Branch protection
- A **ruleset** on `main` requires every change to go through a pull request and blocks force pushes and deletion.
- Even solo, it makes the professional workflow mandatory: a direct `git push` to `main` is rejected with `GH013: Repository rule violations found`.
- **Required approvals = 0** when working alone, because GitHub never lets authors approve their own PR. In a team it would be 1 or 2.

### Feature branch workflow
1. `git switch main` and `git pull`: start from the latest `main`
2. `git switch -c type/description`: create the branch
3. Commit, then `git push -u origin <branch>`
4. Open a PR, squash and merge, delete the branch on GitHub
5. `git switch main`, `git pull`, `git branch -D <branch>`, `git fetch --prune`

### `git switch` vs `git checkout`
`checkout` did too many things (switch branches, restore files, detach HEAD). Git 2.23 split it into `git switch` (branches) and `git restore` (files).

### Merge strategies

| Option | Result on `main` | Use when |
|---|---|---|
| Merge commit | All branch commits plus a merge commit | The full branch history matters |
| **Squash and merge** (our choice) | The whole PR becomes one new commit | One PR = one clean commit |
| Rebase and merge | Branch commits replayed with new hashes | Linear history, every commit kept |

After a squash merge, `git branch -d` refuses to delete the local branch: the squash commit has a different hash, so Git can't see that the branch was merged. Use `-D` after confirming the merge on GitHub.

### Fast-forward
When the local branch has no commits of its own, `git pull` just moves the pointer forward to the remote commit. No merge commit is needed.

### `reset --hard` and the reflog
`git reset --hard origin/main` moves the branch pointer back and discards local changes. The discarded commit isn't deleted immediately: `git reflog` (the local history of where `HEAD` has been) can still find and recover it for a while.

### Solution vs project
- A **project** (`.csproj`) compiles to one DLL.
- A **solution** (`.slnx`) only groups projects. It compiles to nothing.
- One DLL per layer is what lets the compiler control which layer sees which.
- `.slnx` is the XML solution format that .NET 10 creates by default: short, readable, fewer merge conflicts than the old `.sln` full of GUIDs.

### `global.json`
Pins the SDK for the folder: `10.0.400` with `rollForward: latestFeature`.
- The pin is a **minimum within 10.0**, not an exact version.
- SDK 10.0.100 only: the build refuses to run; install a newer SDK.
- SDK 10.0.500: works, rolls forward to 10.0.500.

### Controllers vs Minimal APIs
`dotnet new webapi --use-controllers` creates controller classes. Without the flag, endpoints are lambdas in `Program.cs` (Minimal APIs). Controllers give a clear structure for a layered app and are still common in job codebases.

### `Program.cs`: two halves

```csharp
var builder = WebApplication.CreateBuilder(args);  // config, logging, DI container
builder.Services.AddControllers();                  // services
builder.Services.AddOpenApi();                      // services

var app = builder.Build();                          // DI container built and locked

if (app.Environment.IsDevelopment())
    app.MapOpenApi();
app.UseHttpsRedirection();                          // middleware, in order
app.UseAuthorization();
app.MapControllers();
app.Run();                                          // start Kestrel
```

- **Before `Build()`:** register services, i.e. what the app can create and inject.
- **After `Build()`:** configure the middleware pipeline, i.e. what happens to each request, in order.
- **Kestrel** is ASP.NET Core's built-in web server.

### Transitive project references (the experiment)
- Our references: Api → Business → Data.
- In SDK-style projects, references are **transitive by default**: Api can also see Data.
- **Step 4a:** a probe line in `Program.cs` using `EMart.Data.Class1` **built successfully**.
- **Step 4b:** after adding `<DisableTransitiveProjectReferences>true</DisableTransitiveProjectReferences>` to `EMart.Api.csproj`, the build **failed**:
  `Program.cs(3,23): error CS0234: The type or namespace name 'Data' does not exist in the namespace 'EMart'`
- Conclusion: splitting a solution into projects does not enforce layering by itself. Disabling transitive references does.
- Open point for Part 3: `Program.cs` must still register the `DbContext`. Plan: each layer registers its own services (the **composition root** calls Business, Business calls Data).

### Reading a compiler error
`Program.cs(3,23): error CS0234: ...` = file (line 3, column 23), error code, message. Search the code to find its official explanation.

### Build order
`dotnet build` built Data, then Business, then Api: it follows the dependency graph from the bottom up.

## 2. Commands Used

| Command | What it does |
|---|---|
| `git switch -c <branch>` | Create a branch and switch to it |
| `git branch` | List local branches (`*` = current) |
| `git diff` | Show unstaged line changes before committing |
| `git push -u origin <branch>` | First push of a new branch, sets upstream |
| `git branch -D <branch>` | Force-delete a local branch |
| `git fetch --prune` | Remove local references to branches deleted on GitHub |
| `git reset --hard origin/main` | Make local `main` match GitHub exactly (discards local work) |
| `git commit --allow-empty -m "..."` | Commit with no file changes (used to test the protection) |
| `dotnet new globaljson --sdk-version ... --roll-forward ...` | Pin the SDK |
| `dotnet new sln -n EMart` | Create the solution |
| `dotnet new webapi -n ... -o ... --use-controllers` | Create the Web API project |
| `dotnet new classlib -n ... -o ...` | Create a class library |
| `dotnet sln add <projects>` | Add projects to the solution |
| `dotnet add <project> reference <project>` | Add a project reference |
| `dotnet build` | Restore packages and compile all projects |
| `dotnet run --project <project>` | Build and start the API |

## 3. Interview Questions

**Q1. Why protect `main` if you work alone?**
It makes the PR workflow mandatory, so nothing reaches `main` without going through a branch and a PR, and it blocks force pushes that would rewrite history. Approvals are set to 0 because GitHub doesn't let authors approve their own PRs.

**Q2. Merge commit vs squash vs rebase?**
A merge commit keeps all branch commits plus a merge commit. Squash turns the whole PR into one commit. Rebase replays each commit on top of `main` with new hashes. I use squash so each PR is one clean commit on `main`.

**Q3. What is a fast-forward merge?**
When the target branch has no new commits of its own, Git just moves its pointer forward to the other branch's commit. No merge commit is created.

**Q4. I ran `git reset --hard` by mistake. Is my work gone?**
Committed work usually isn't. `git reflog` shows where `HEAD` has been, and the commit can be recovered from there. Uncommitted changes are lost.

**Q5. Difference between a solution and a project?**
A project compiles to one assembly (DLL). A solution only groups projects for the IDE and the build; it produces no output.

**Q6. Why do services go before `builder.Build()` and middleware after it?**
`Build()` creates the dependency injection container from everything registered and locks it, so services must be registered first. Middleware runs on the built app and defines the order every request passes through; it often needs services, so the container must already exist.

**Q7. What does `global.json` do?**
It pins the SDK version for the folder so every machine and CI build uses a compatible SDK. With `rollForward: latestFeature`, the pinned version is a minimum within the major/minor version: older SDKs fail, newer feature bands are used.

**Q8. Does splitting a solution into Api, Business and Data projects enforce layering?**
Not by itself. In SDK-style projects, project references are transitive, so the API project can use Data types through Business. I proved it with a probe line that compiled, then set `DisableTransitiveProjectReferences` to `true` in the API project, and the same line failed with CS0234.

**Q9. Controllers or Minimal APIs?**
Minimal APIs define endpoints as lambdas, which is concise for small services. Controllers group endpoints into classes, which gives clear structure in a layered application. I chose controllers for that structure.

**Q10. What is Kestrel?**
ASP.NET Core's built-in, cross-platform web server. It receives the HTTP request and passes it into the middleware pipeline.

## 4. Mistakes to Avoid

- Skipping `git diff` before `git add`. Reviewing your own diff is what stops secrets and debug code from being committed.
- Forgetting to undo a test commit on `main` (`git reset --hard origin/main`). The local and remote `main` diverge.
- Vague interview answers like "because we configured it so". Name the mechanism: transitive references, the DI container, the middleware pipeline.
- Saying the pinned SDK in `global.json` is an exact version. With `latestFeature` it's a minimum.
