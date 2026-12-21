# LaTeX Environment Development Guide

This document provides detailed development guidance for latex-environment.

## Architecture

### Development Environment
The repository uses a Docker-based development container that automatically sets up:
- **TeXLive 2025** with full Japanese support (uplatex/platex)
- **textlint** for Japanese academic writing style checking
- **TeXLab** for advanced LaTeX language support and real-time syntax checking
- **VSCode extensions**: LaTeX Workshop, TeXLab, GitHub Pull Requests, textlint
- **Base image**: `ghcr.io/smkwlab/texlive-ja-textlint:2026e` (source of truth: `.devcontainer/devcontainer.json`)

### Build System
- **latexmk**: Automated LaTeX compilation with dependency tracking
- **Configuration**: `.latexmkrc` defines the build process:
  - Default toolchain (`$pdf_mode=3`, i.e. DVI → PDF): `$latex` uses uplatex,
    `$bibtex` uses upbibtex, `$makeindex` uses upmendex, `$dvipdf` uses dvipdfmx.
    Each variable holds the full command string with options (e.g. `$latex` adds
    `-synctex=1 -halt-on-error -file-line-error -interaction=nonstopmode`; `$dvipdf`
    and `$makeindex` include `%O -o %D %S`) — see `.latexmkrc` for the exact strings.
  - Alternative: platex toolchain (commented out in config)
  - `.latexmkrc` only configures the engine commands; latexmk reruns each step as
    needed until cross-references, the index, and the bibliography are resolved
- **SyncTeX**: Bidirectional navigation between .tex source and PDF output

### CI/CD Workflow
- **GitHub Actions**: Automatically builds PDFs on:
  - Pull requests (for review)
  - Tags (for releases)
- **Action**: Uses `smkwlab/latex-release-action` (the current version is pinned in `.github/workflows/latex-build.yml`)
- **Default target**: `main.tex` (configurable via `tex_file` input)

### Workflow File Validation
GitHub Actions YAML files are validated automatically to catch syntax
errors before they cause failed runs:
- **Workflow**: `.github/workflows/lint.yml`
- **Triggers**: Pushes and PRs touching `.github/workflows/**` or `.yamllint.yml`
- **Tools**:
  - **yamllint** — YAML syntax and formatting (config in `.yamllint.yml`)
  - **actionlint** — GitHub Actions schema, expressions, and `run:` shell checks
- This mirrors the `smkwlab/.github` org-standard lint workflow, adding
  yamllint because this repository ships a `.yamllint.yml` config.

### Version Management System
- **Primary versioning**: the texlive-ja-textlint image tag in
  `.devcontainer/devcontainer.json` (legacy git tags are deprecated)
- **CHANGELOG.md**: Release history and migration notes
- **Automated updates**: `check-texlive-updates.yml` opens a PR when a new
  texlive-ja-textlint image is released

### Branch Strategy
- **main**: Development branch with full management files
- **release**: Clean template branch for user consumption
- **feature branches**: Development work, PR-based workflow

### Release Branch Management
The release branch contains only files needed by template users:

**Included in release branch:**
- README.md (usage instructions)
- .devcontainer/ (container configuration)
- .latexmkrc, .textlintrc (LaTeX settings)
- User-facing workflows (latex-build.yml, ai-reviewer.yml,
  branch-cleanup.yml, pr-auto-cleanup.yml)

**Excluded from release branch:**
- CLAUDE.md, docs/ (development-specific)
- CHANGELOG.md, DEPENDENCY-UPDATE.md (management docs)
- Management workflows (check-texlive-updates.yml,
  update-release-branch.yml, lint.yml)
- main.tex (students provide their own documents)

The authoritative exclusion list is `NON_LATEX_ENVIRONMENT_FILES` in
`.github/workflows/update-release-branch.yml`.

The release branch is rebuilt from main on every push that changes a file it
ships: the `paths-ignore` list on the push trigger mirrors
`NON_LATEX_ENVIRONMENT_FILES`, so a push whose changes are all management
files is ignored, and nothing gates the update beyond that. Running the
workflow manually (`workflow_dispatch`) rebuilds the branch unconditionally.

## File Structure Conventions

### Core Files
- `main.tex`: Default LaTeX document name expected by GitHub Actions
- `.latexmkrc`: LaTeX compilation configuration
- `.textlintrc`: Japanese text linting rules
- `.devcontainer/devcontainer.json`: Container environment setup

### Management Files (main branch only)
- `CHANGELOG.md`: Release history
- `DEPENDENCY-UPDATE.md`: Update procedures for maintainers

### VSCode Integration
- **Real-time syntax checking** via TeXLab
- **Intelligent code completion** for LaTeX commands and environments
- **Auto-build on save** (configurable in settings)
- **SyncTeX keybindings**:
  - **Ctrl+Alt+J** (Cmd+Option+J on Mac): Jump from .tex to PDF location
  - **Ctrl+Click** (Cmd+Click on Mac): Jump from PDF to .tex source
- **External viewer support** (Skim on macOS)
- **Diagnostics** for syntax errors, warnings, and style issues

## Development Workflow

### For Template Improvements
1. Work in main branch
2. Test changes in development environment
3. Update documentation as needed
4. Create PR for review

### For Dependency Updates
1. Check DEPENDENCY-UPDATE.md for procedures
2. Update .devcontainer/devcontainer.json with new image
3. Test compilation with sample documents
4. GitHub Actions will automatically create release

### For Version Management
1. The texlive-ja-textlint image tag in `.devcontainer/devcontainer.json`
   is the primary version identifier (legacy semantic-version git tags are
   deprecated)
2. Update CHANGELOG.md for notable changes
3. Release branch updates are automated via `update-release-branch.yml`

## Testing Guidelines

### Local Testing
```bash
# Test container build
docker build -f .devcontainer/Dockerfile .devcontainer/

# Test LaTeX compilation
latexmk main.tex
latexmk -c

# Test textlint
textlint *.tex
```

### Validating Workflow Files Locally
Run the same checks CI performs before pushing workflow changes:
```bash
# Install tools (macOS)
brew install yamllint actionlint

# Install tools (Ubuntu/Debian)
#   yamllint: from apt (or `pipx install yamllint`)
sudo apt-get install -y yamllint
#   actionlint: download the pinned install script to a file, review it,
#   then run it (avoids piping unreviewed remote code straight into bash).
#   Version matches CI's rhysd/actionlint@v1.7.7. See
#   https://github.com/rhysd/actionlint/blob/main/docs/install.md
curl -sSfO https://raw.githubusercontent.com/rhysd/actionlint/v1.7.7/scripts/download-actionlint.bash
bash download-actionlint.bash 1.7.7        # downloads ./actionlint
sudo install actionlint /usr/local/bin/    # put it on PATH

# YAML syntax and formatting (uses .yamllint.yml)
yamllint -c .yamllint.yml .github/workflows/

# GitHub Actions schema, expressions, and shell checks
actionlint
```
Both commands should exit cleanly with no output. Fix any reported
issues before committing — the `Lint Workflows` CI job runs these same
checks on pull requests.

### Integration Testing
- Test with both platex and uplatex workflows
- Verify VSCode extension functionality
- Test on multiple platforms (macOS, Windows WSL, Linux)
- Validate Japanese character handling

## Ecosystem Integration

### Related Repositories

#### Core Infrastructure
- **texlive-ja-textlint**: Base Docker image with LaTeX + textlint
- **latex-release-action**: GitHub Action for automated LaTeX compilation
- **aldc**: Command-line tool for deploying this environment

#### Templates Using This Environment
- **sotsuron-template**: Unified thesis template (undergraduate/graduate)
- **ise-report-template**: Information Science Exercise HTML reports with textlint
- **wr-template**: Weekly report template
- **latex-template**: Basic LaTeX template
- **sotsuron-report-template**: Report template for thesis work

#### Supporting Tools
- **ai-academic-paper-reviewer**: AI-powered academic paper review GitHub Action
- **student-repo-management**: Administrative tools and workflows

### Dependency Chain
```
texlive-ja-textlint (Docker base)
    ↓
latex-environment (this repository - DevContainer template)
    ↓
├── sotsuron-template (LaTeX thesis)
├── ise-report-template (HTML reports with textlint)
├── wr-template (Weekly reports)
├── latex-template (Basic LaTeX)
└── sotsuron-report-template (Thesis reports)

Supporting Infrastructure:
├── latex-release-action → (Used by LaTeX templates)
├── ai-academic-paper-reviewer → (Used by thesis repos)
├── aldc → (Deploys this environment)
└── student-repo-management → (Management workflows)
```

### Version Coordination
- Monitor texlive-ja-textlint updates
- Test compatibility before releasing
- Update dependent templates as needed
- Coordinate with ecosystem maintainers

## Security and Permission Guidelines

### 🚨 CRITICAL: GitHub Administration Rules

#### Git and GitHub Operations
- **NEVER use `--admin` flag** with `gh pr merge` or similar commands
- **NEVER bypass Branch Protection Rules** without explicit user permission
- **ALWAYS respect the configured workflow**: approval process, status checks, etc.

#### When Branch Protection Blocks Operations
1. **Report the situation** to user with specific error message
2. **Explain available options**:
   - Wait for required approvals
   - Wait for status checks to pass
   - Use `--auto` flag for automatic merge after requirements met
   - Request explicit permission for admin override (emergency only)
3. **Wait for user instruction** - never assume intent

#### Proper Error Handling Example
```bash
# When this fails:
gh pr merge 90 --squash --delete-branch
# Error: Pull request is not mergeable: the base branch policy prohibits the merge

# CORRECT response:
echo "Branch Protection Rules prevent merge. Options:"
echo "1. Wait for required approvals (currently need: 1)"
echo "2. Wait for status checks (currently pending: build-and-release-pdf)"
echo "3. Use --auto to merge automatically when requirements met"
echo "4. Request admin override (emergency only)"
echo "Please specify how to proceed."

# WRONG response:
gh pr merge 90 --squash --delete-branch --admin  # NEVER DO THIS
```

#### Emergency Admin Override
- Only use `--admin` flag when explicitly requested by user
- Document the reason for override in commit/PR description
- Report the action taken and why it was necessary

### Rationale
Branch Protection Rules exist to:
- Ensure code quality through required reviews
- Prevent accidental breaking changes
- Maintain audit trail of changes
- Enforce consistent development workflow

Bypassing these rules undermines repository security and development process integrity.