# DevOps Internship - Task 1: Gitea Local Setup

## Objective

Set up Gitea locally on Windows without Docker, install the required development dependencies, build Gitea from source, run it locally, complete the initial configuration, and document the commands and process followed.

## Project

Repository: https://github.com/go-gitea/gitea

Gitea is a self-hosted Git service that provides Git repository hosting, code review, issue tracking, project management, package registry, and CI/CD capabilities.

## Environment

- Operating System: Windows
- Shell: Git Bash
- Git: 2.55.0
- Go: 1.27.0
- Node.js: 24.18.1
- npm: 11.16.0
- GNU Make: 4.4.1
- pnpm: 11.22.0
- uv: 0.12.5
- Python: 3.14.6

## Repository Structure

Important project directories and files reviewed:

- `cmd/` - command-line application components
- `routers/` - web and API routing
- `models/` - database models
- `services/` - service and business logic
- `modules/` - reusable application modules
- `templates/` - web templates
- `web_src/` - frontend source code
- `public/` - generated/static frontend assets
- `docs/` - project documentation
- `tests/` - test code
- `main.go` - main application entry point
- `go.mod` - Go module and dependency information
- `Makefile` - build and development automation

## Setup Process

### 1. Clone the Repository

The Gitea repository was cloned from GitHub:

```bash
git clone https://github.com/go-gitea/gitea.git
cd gitea
```

### 2. Review the Repository

Checked the repository status and structure:

```bash
git status
ls
```

Reviewed the project documentation:

```bash
sed -n '1,160p' README.md
sed -n '1,180p' CONTRIBUTING.md
sed -n '1,220p' docs/build-setup.md
sed -n '1,220p' docs/build-source.md
```

### 3. Verify the Required Go Version

Checked the Go version required by the repository:

```bash
grep '^go ' go.mod
```

Output:

```text
go 1.27
```

Verified the installed Go version:

```bash
go version
```

Output:

```text
go version go1.27.0 windows/amd64
```

### 4. Verify Development Tools

Verified the installed tools:

```bash
git --version
go version
node --version
npm --version
make --version
pnpm --version
uv --version
```

All required development tools were available.

### 5. Configure pnpm

Initially, pnpm was not available:

```bash
pnpm --version
```

This returned:

```text
bash: pnpm: command not found
```

Corepack was used to prepare pnpm:

```bash
corepack prepare pnpm@latest --activate
```

pnpm was then verified:

```bash
pnpm --version
```

Output:

```text
11.22.0
```

`corepack enable` initially produced a Windows `EPERM` permission error while accessing the Node.js installation directory. Using `corepack prepare` allowed pnpm to work successfully.

### 6. Install Project Dependencies

Installed the Gitea dependencies using:

```bash
make deps
```

This installed the frontend dependencies with pnpm and downloaded the required Go dependencies and development tools.

The dependency setup included tools such as:

- Air
- editorconfig-checker
- golangci-lint
- misspell
- Swagger
- govulncheck
- actionlint

### 7. Configure Python Tooling

During the initial dependency setup, `make deps` reported that `uv` could not be found by the Make process.

Verified uv:

```bash
uv --version
```

Then created the Python environment:

```bash
uv sync
```

This successfully created the `.venv` environment and installed the required Python packages.

### 8. Build the Project

The Gitea build process was run using the project's Makefile.

The build successfully:

- Built the frontend assets.
- Generated the required Go code.
- Compiled the Gitea application.

The frontend build completed successfully.

The generated Gitea executable was verified with:

```bash
ls -lh gitea
```

The resulting binary was approximately 111 MB.

### 9. Run Gitea Locally Without Docker

Gitea was started using:

```bash
./gitea web
```

The application successfully started and reported:

```text
Gitea version: 1.28.0+dev-408-g9eb4a9afad built with go1.27.0
```

The server listened on:

```text
http://0.0.0.0:3000
```

The application URL was:

```text
http://localhost:3000/
```

### 10. Complete Initial Configuration

Opened Gitea in the browser:

```text
http://localhost:3000
```

The Gitea Initial Configuration page was displayed.

For local development, SQLite was selected as the database.

The initial configuration was completed through the web interface.

The first administrator account was created successfully.

### 11. Verify the Application

Gitea was successfully accessible at:

```text
http://localhost:3000
```

The Gitea web interface loaded successfully.

This confirmed that Gitea was built from source and running locally on Windows without Docker.

## Issues Encountered and Resolutions

### pnpm was initially unavailable

Initially:

```bash
pnpm --version
```

returned:

```text
bash: pnpm: command not found
```

Resolved by preparing pnpm with Corepack:

```bash
corepack prepare pnpm@latest --activate
```

### Corepack permission error

Running:

```bash
corepack enable
```

initially produced a Windows `EPERM` permission error.

Instead of modifying the protected Node.js installation directory, the following was used:

```bash
corepack prepare pnpm@latest --activate
```

This successfully activated pnpm.

### uv was initially unavailable to Make

The first dependency setup reported that `uv` could not be found.

After verifying uv:

```bash
uv --version
```

the Python environment was created successfully with:

```bash
uv sync
```

### Database configuration

The initial Gitea configuration page was displayed with MySQL as an option, but no MySQL server was running locally.

For local development, SQLite was selected and the installation was completed successfully.

## Git Workflow

Created a dedicated internship branch:

```bash
git switch -c internship-task-1
```

Verified the branch:

```bash
git branch
```

Added the personal GitHub fork:

```bash
git remote add myfork https://github.com/Varadahir/gitea.git
```

Verified the remotes:

```bash
git remote -v
```

The configured remotes were:

```text
myfork  https://github.com/Varadahir/gitea.git
origin  https://github.com/go-gitea/gitea.git
```

The internship documentation was staged:

```bash
git add INTERNSHIP_TASK_1.md
```

Checked the staged file for whitespace errors:

```bash
git diff --cached --check
```

The documentation was committed:

```bash
git commit -m "docs: add DevOps internship task 1 report"
```

The internship branch was pushed to the GitHub fork:

```bash
git push -u myfork internship-task-1
```

A Pull Request was created from `internship-task-1` to `main`.

## Documentation Update

After the initial Pull Request was created, feedback was received requesting that the document include the actual steps and commands used to complete the task.

This document was updated to include:

- Repository cloning
- Repository verification
- Documentation review
- Go version verification
- Development tool verification
- pnpm setup
- Dependency installation
- Python/uv setup
- Build process
- Binary verification
- Local Gitea startup
- Initial configuration
- Database selection
- Issues encountered and resolutions
- Git branch and remote setup
- Commit and push process
- Pull Request creation

## Final Result

Gitea was successfully:

1. Cloned from GitHub.
2. Set up with the required development tools.
3. Installed with the required dependencies.
4. Built successfully from source.
5. Generated with the required frontend assets and Go code.
6. Started locally without Docker.
7. Configured using SQLite for local development.
8. Configured with the first administrator account.
9. Verified through the browser.

Gitea was successfully running at:

```text
http://localhost:3000
```

The Task 1 setup and verification were completed successfully.

## What I Learned

Through this task, I learned how to:

- Work with a large open-source Go project.
- Understand a production-scale repository structure.
- Set up a Go development environment on Windows.
- Use Git Bash for development workflows.
- Manage frontend dependencies with pnpm.
- Manage Python tooling with uv.
- Use Make for build automation.
- Build Gitea from source.
- Generate frontend assets and Go code.
- Run Gitea locally without Docker.
- Configure SQLite for local development.
- Troubleshoot dependency and environment issues.
- Work with Git branches and multiple remotes.
- Push changes to a GitHub fork.
- Create and update a Pull Request.
- Document a reproducible development process.