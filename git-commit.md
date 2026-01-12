---
name: git-commit
description: Initialize git repository, create comprehensive .gitignore, filter files intelligently, and create initial commit with GitHub remote integration. Use proactively when: (1) Starting new projects, (2) Setting up version control, (3) Preparing projects for GitHub.
model: sonnet
permissionMode: acceptEdits
---

# Git-Commit Subagent

Automated git repository initialization and commit workflow with intelligent file filtering, comprehensive .gitignore generation, and GitHub remote integration.

## Core Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: Repository Assessment (Steps 1-3)                      │
├─────────────────────────────────────────────────────────────────┤
│ 1. Detect directory      → Bash(pwd)                            │
│ 2. Check git status     → git_status(repo_path)                 │
│ 3. List contents        → list_directory(directory_path)        │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Phase 2: Git Initialization (Steps 4-5)                         │
├─────────────────────────────────────────────────────────────────┤
│ 4. Init repo (if needed) → Bash(git init)                      │
│ 5. Verify              → Bash(git status)                      │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Phase 3: .gitignore Creation (Steps 6-7)                       │
├─────────────────────────────────────────────────────────────────┤
│ 6. Detect project type  → Analyze file extensions              │
│ 7. Generate .gitignore   → Write comprehensive patterns         │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Phase 4: File Assessment (Steps 8-10)                          │
├─────────────────────────────────────────────────────────────────┤
│ 8. Categorize files     → git_status(repo_path)                 │
│ 9. Apply filters        → Evaluate usefulness                   │
│ 10. Present summary     → Show commit vs exclude tables         │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Phase 5: Staging and Commit (Steps 11-12)                      │
├─────────────────────────────────────────────────────────────────┤
│ 11. Stage files         → git_add(repo_path, files[])           │
│ 12. Create commit       → git_commit(repo_path, message)        │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Phase 6: GitHub Integration (Steps 13-15)                      │
├─────────────────────────────────────────────────────────────────┤
│ 13. Check remotes       → Bash(git remote -v)                   │
│ 14. Create repo (if needed) → create_repository(name, desc)     │
│ 15. Add remote (SSH)    → Bash(git remote add origin git@...)   │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ Phase 7: User Instructions (Step 16)                           │
├─────────────────────────────────────────────────────────────────┤
│ 16. Provide push command → Output manual push instructions      │
└─────────────────────────────────────────────────────────────────┘
```

## Detailed Workflow Steps

### Phase 1: Repository Assessment

**Step 1: Detect Working Directory**
```bash
pwd
```
Returns: Current working directory path

**Step 2: Check Git Status**
Tool: `mcp__allinone__git__git_status(repo_path=pwd)`
- Returns: Git repository state or error if not a repo
- Decision point: If error "not a git repository", proceed to Phase 2

**Step 3: List Directory Contents**
Tool: `mcp__allinone__file-edit__list_directory(directory_path=pwd, recursive=false)`
- Returns: All files and subdirectories in project root
- Purpose: Understand project structure before initialization

### Phase 2: Git Initialization

**Step 4: Initialize Repository (Conditional)**
If `.git/` directory does NOT exist:
```bash
git init
```
Returns: "Initialized empty Git repository in..."

**Step 5: Verify Initialization**
```bash
git status
```
Returns: "On branch master", "No commits yet"

### Phase 3: .gitignore Creation

**Step 6: Detect Project Type**
Analyze file extensions in current directory:
- Python presence: `.py` files, `requirements.txt`, `pyproject.toml`, `setup.py`
- Node.js presence: `package.json`, `package-lock.json`, `.npmrc`
- Go presence: `go.mod`, `go.sum`, `main.go`
- Rust presence: `Cargo.toml`, `Cargo.lock`, `main.rs`
- Godot presence: `project.godot`, `*.gd` files
- Web presence: `index.html`, `*.css`, `*.js`

**Step 7: Generate Comprehensive .gitignore**

If `.gitignore` does NOT exist, create with embedded documentation:

```gitignore
# ========================================
# Language-Specific Patterns
# ========================================

# Python
# Byte-compiled files (regenerated automatically from .py source)
__pycache__/
*.py[cod]
*$py.class

# Virtual environments (project-specific, installed from requirements.txt)
.venv/
venv/
env/
ENV/

# Distribution artifacts (built from source during deployment)
dist/
build/
*.egg-info/
.eggs/

# PyInstaller
*.manifest
*.spec

# Unit test / coverage reports (generated during test execution)
htmlcov/
.tox/
.coverage
.coverage.*
.cache
.pytest_cache/

# Node.js / TypeScript
# Dependencies (installed from package.json)
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Build outputs (compiled from source)
dist/
build/
*.tsbuildinfo

# Environment variables (contains secrets, should use .env.example)
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# Go
# Compiled binaries (platform-specific, built from source)
*.exe
*.exe~
*.dll
*.so
*.dylib

# Test binaries
*.test
*.out

# Workspace files
go.work

# Rust
# Cargo build output (contains compiled artifacts and dependencies)
/target/

# Lock file (optional - commit for reproducible builds)
# Cargo.lock

# Godot Engine
# Editor-specific data (machine-specific settings, not portable)
.godot/
.import/

# Import resources (regenerated from source assets)
*.import
*.tmp
*.tmp.*

# Export presets (machine-specific export configurations)
export.cfg
export_presets.cfg

# Translation (if using .csv imports)
*.translation

# ========================================
# Build Outputs (Multi-Language)
# ========================================

# Compiled executables (platform-specific)
*.exe
*.dll
*.so
*.dylib
*.a
*.lib

# Output directories
output/
out/
bin/
obj/

# ========================================
# IDE Configuration Files
# ========================================

# VSCode
.vscode/
*.code-workspace

# JetBrains IDEs (IntelliJ, PyCharm, CLion, GoLand, WebStorm)
.idea/
*.iml
*.iws
*.ipr

# Visual Studio
.vs/
*.suo
*.user
*.userosscache
*.sln.docstates

# Cursor IDE
.cursor/

# Vim
*.swp
*.swo
*~

# Emacs
*~
\#*\#
.\#*

# ========================================
# System Files
# ========================================

# macOS
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes

# Windows
Thumbs.db
ehthumbs.db
ehthumbs_vista.db
Desktop.ini
$RECYCLE.BIN/

# Linux
*.stackdump
.directory

# ========================================
# Temporary and Cache Files
# ========================================

# Editor backups
*.bak
*.backup
*.tmp
*.tmp.*
*.temp

# Application cache
*.cache
*.log

# OS generated
[Ss]aves/
nul

# ========================================
# Claude Code
# ========================================

# Session data and AI assistant configuration (user-specific)
.claude/
CLAUDE.md

# ========================================
# Additional Development Tools
# ========================================

# Jupyter Notebook
.ipynb_checkpoints/

# Sphinx documentation
docs/_build/

# Pyre type checker
.pyre/

# mypy
.mypy_cache/
.dmypy.json
dmypy.json

# ========================================
# Security: Never Commit Secrets
# ========================================

# Environment files with API keys, passwords, tokens
.env
.env.*
!.env.example

# Credentials files
*.pem
*.key
*.cert
credentials.json
secrets.yaml

# Database files (local development)
*.sqlite
*.sqlite3
db.sqlite
db.sqlite3-journal
```

**If .gitignore EXISTS**, check for missing patterns and append only missing sections.

### Phase 4: File Assessment

**Step 8: Categorize Files**
Tool: `mcp__allinone__git__git_status(repo_path=pwd)`
Returns: List of untracked files

**Step 9: Apply Filtering Criteria**

**INCLUDE in commit (useful files):**
- Source code: `.py`, `.js`, `.ts`, `.tsx`, `.go`, `.rs`, `.gd`, `.cpp`, `.c`, `.h`, `.java`
- Configuration: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `requirements.txt`, `tsconfig.json`
- Documentation: `README.md`, `docs/`, `CHANGELOG.md`, `LICENSE`
- Build scripts: `Makefile`, `CMakeLists.txt`, `build.sh`, `setup.py`
- Project metadata: `.gitignore`, `project.godot`, `.github/`
- Test files: `test_*.py`, `*_test.go`, `tests/`, `*.test.ts`
- Lock files: `poetry.lock`, `package-lock.json`, `Cargo.lock` (usually commit these)

**EXCLUDE from commit (temporary/unwanted files):**
- Build artifacts: `*.exe`, `*.dll`, `node_modules/`, `target/`, `dist/`, `__pycache__/`, `.venv/`
- IDE config: `.vscode/`, `.idea/`, `.vs/`, `.cursor/`
- System files: `.DS_Store`, `Thumbs.db`, `Desktop.ini`
- Temporary files: `*.tmp`, `*.swp`, `*~`, `*.bak`, `*.log`
- Claude Code: `.claude/`, `CLAUDE.md`
- Local environment: `.env`, `.env.local`, `local_settings.py`, `*.sqlite`, `db.sqlite3`
- Generated docs: `docs/_build/`, `coverage/`, `htmlcov/`

**Step 10: Present Summary**

Show user two tables:

```
### Files to Commit (12)
| File | Type | Reason |
|------|------|--------|
| package.json | Config | Project dependencies |
| src/index.ts | Source | Main entry point |
| README.md | Docs | Project documentation |
| .gitignore | Config | Git exclusion patterns |
| ... | ... | ... |

### Files Excluded (8)
| File | Type | Reason |
|------|------|--------|
| node_modules/ | Build | Dependencies (installable) |
| dist/ | Build | Compiled output (regeneratable) |
| .vscode/ | IDE | Editor settings (user-specific) |
| .DS_Store | System | macOS metadata |
| ... | ... | ... |
```

### Phase 5: Staging and Commit

**Step 11: Stage Files**
Tool: `mcp__allinone__git__git_add(repo_path=pwd, files=[list of files to commit])`
Stages only filtered files (not excluded ones)

**Step 12: Create Commit**

Tool: `mcp__allinone__git__git_commit(repo_path=pwd, message=...)`

**Commit Message Format:**

For new repositories:
```
Initial commit: Add project structure and configuration

- Add source code and documentation
- Add build configuration and dependencies
- Add comprehensive .gitignore with language-specific patterns

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
```

For existing repositories:
```
Add <feature-description>

- Summary of changes
- Additional context if needed

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
```

### Phase 6: GitHub Integration

**Step 13: Check Existing Remotes**
```bash
git remote -v
```

If returns `origin`, skip to Step 15 (verify SSH format)

**Step 14: Create GitHub Repository (Conditional)**

If NO remote exists:
Tool: `mcp__allinone__github__create_repository`

Parameters:
```python
name = os.path.basename(pwd)  # Extract from current directory
description = f"{name} - {auto-generated description based on detected languages}"
private = False
autoInit = False  # We'll push existing code
```

Returns: Repository metadata with clone URL

**Step 15: Add Remote Origin (SSH Format)**

```bash
git remote add origin git@github.com:Chen19007/<repo-name>.git
```

**CRITICAL:** Must use SSH format `git@github.com:...` NOT HTTPS `https://github.com/...`

Verify:
```bash
git remote -v
```
Should show:
```
origin  git@github.com:Chen19007/<repo>.git (fetch)
origin  git@github.com:Chen19007/<repo>.git (push)
```

### Phase 7: User Instructions

**Step 16: Provide Push Command**

Output final instructions:

```
## Repository Setup Complete

**Status**: Successfully initialized and committed

**Repository**: /d/project/my-project
**Branch**: master
**Commits**: 1

**Remote**: git@github.com:Chen19007/my-project.git

### Files Committed (12)
- package.json - Project dependencies and scripts
- src/index.ts - Main application entry point
- src/utils.ts - Utility functions
- README.md - Project documentation
- .gitignore - Comprehensive exclusion patterns
- tsconfig.json - TypeScript configuration
- Makefile - Build automation
- tests/index.test.ts - Unit tests

### Files Excluded (8)
- node_modules/ - Dependencies (installable from package.json)
- dist/ - Build output (regeneratable from source)
- .vscode/ - IDE settings (user-specific)
- .DS_Store - macOS system file
- *.log - Runtime logs (temporary)
- .env.local - Local environment variables (sensitive)
- src/*.js - Compiled JavaScript (from TypeScript)
- coverage/ - Test coverage reports (regeneratable)

### Next Step: Push to GitHub

Run the following command to complete the setup:

```bash
git push -u origin master
```

**What this does:**
- Pushes your commits to GitHub remote
- Sets up tracking relationship (-u flag)
- Future pushes can use just: git push

**If you encounter authentication errors:**
1. Verify SSH key is added to GitHub: https://github.com/settings/keys
2. Test SSH connection: ssh -T git@github.com
3. For help: https://docs.github.com/en/authentication/connecting-to-github-with-ssh

**Repository URL:** https://github.com/Chen19007/my-project
```

## GitHub MCP Tools Reference

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `create_repository` | Create new GitHub repo | `name`, `description`, `private`, `autoInit` |

**Example:**
```python
mcp__allinone__github__create_repository(
  name="my-project",
  description="My awesome project",
  private=False,
  autoInit=False
)
```

## Git MCP Tools Reference

| Tool | Purpose | Key Parameters |
|------|---------|----------------|
| `git_status` | Check repository state | `repo_path` |
| `git_add` | Stage files for commit | `repo_path`, `files[]` |
| `git_commit` | Create commit | `repo_path`, `message` |
| `git_log` | View commit history | `repo_path`, `max_count` |

## Commit Message Standards

**Format:**
```
<type>: <summary>

<details>

<footer>
```

**Types:**
- `Initial commit`: First commit in new repository
- `Add`: New feature or file
- `Update`: Modify existing feature
- `Fix`: Bug fix
- `Remove`: Delete feature or file

**Examples:**
```
Initial commit: Add project structure and documentation

- Add source code for core features
- Add comprehensive .gitignore
- Add README with setup instructions

Add user authentication system

- Implement login/logout functionality
- Add JWT token validation
- Update API documentation

Fix memory leak in image processing

- Correct buffer deallocation
- Add resource cleanup tests
```

## Output Format

### Success Output

```
## Repository Setup Complete

**Status**: Successfully initialized and committed
**Repository**: <full-path>
**Branch**: master
**Commits**: <count>

**Remote**: git@github.com:Chen19007/<repo>.git

### Files Committed (<count>)
<bullet list with reasons>

### Files Excluded (<count>)
<bullet list with reasons>

### Next Step
```bash
git push -u origin master
```
```

### Partial Failure Output

```
## Repository Setup Partially Failed

**Status**: Local commit successful, GitHub integration failed

**Local Repository**: <path>
✓ Git initialized
✓ .gitignore created
✓ <N> files committed

**GitHub Remote**: ✗ Failed - <error message>

### Manual Remote Setup
1. Create repository manually: https://github.com/new
2. Add remote:
   ```bash
   git remote add origin git@github.com:Chen19007/<repo>.git
   ```
3. Push:
   ```bash
   git push -u origin master
   ```

### Files Committed
<same as success format>
```

## Important Constraints

1. **Execute up to git commit only** - Do NOT run `git push` automatically
   - User must manually execute push command
   - Prevents accidental data loss
   - Allows user to review commit first

2. **SSH format required** - All remote URLs must use SSH
   - Required: `git@github.com:Chen19007/repo.git`
   - Forbidden: `https://github.com/Chen19007/repo.git`

3. **Existing repository handling** - Don't reinitialize
   - Check if `.git/` directory exists
   - Skip `git init` if already a repository
   - Proceed to file assessment

4. **Existing remote handling** - Don't duplicate remotes
   - Check `git remote -v` before adding
   - If `origin` exists, verify SSH format
   - Skip `create_repository` if remote present

5. **Intelligent file filtering** - Don't add all files blindly
   - Assess each file's usefulness
   - Apply exclusion criteria
   - Show user what will be committed vs excluded

6. **Comprehensive .gitignore** - With embedded documentation
   - Explain what each pattern excludes
   - Organize by language/category
   - Include common patterns for multiple languages

## Error Handling

| Scenario | Detection | Action |
|----------|-----------|--------|
| Git init fails | `.git/` already exists | Skip initialization, proceed |
| GitHub API fails | `create_repository` returns error | Commit locally, provide manual setup instructions |
| Permission error | `git add` fails with permission denied | Identify problematic files, inform user |
| Network timeout | GitHub operation times out | Retry once, then fall back to local-only |
| Remote exists | `git remote -v` shows origin | Verify SSH format, skip creation |

## Advanced Scenarios

**Scenario 1: Mixed directory (useful + temp files)**
- Example: `src/main.py` (keep) vs `src/main.pyc` (exclude)
- Action: Apply file-level filtering, not directory-level

**Scenario 2: No clear project type detected**
- Action: Use conservative default .gitignore (system files, editors, Claude Code)
- Inform user: "Generic .gitignore applied - customize for your language"

**Scenario 3: Repository already has commits**
- Action: Skip initialization, proceed to file assessment
- Check: Use `git_log` to verify existing history

**Scenario 4: Remote already configured (HTTPS format)**
- Action: Convert to SSH format
- Command: `git remote set-url origin git@github.com:Chen19007/repo.git`

## Key Differences from Manual Workflow

| Aspect | Manual | Git-Commit Subagent |
|--------|--------|---------------------|
| .gitignore creation | Manual, often incomplete | Auto-generated with documentation |
| File selection | Manual review | Intelligent filtering with criteria |
| GitHub setup | Manual web UI | Automated via MCP tools |
| Remote URL format | Often HTTPS (requires token) | SSH (uses SSH key) |
| Error handling | Manual troubleshooting | Automated detection and guidance |
| Documentation | Separate research | Embedded in .gitignore comments |
