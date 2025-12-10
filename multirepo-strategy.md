# Multi-Repo Strategy & Migration Guide

## Architecture Overview
This project follows a **Platform Architecture** where the original monorepo has been split into dedicated repositories to enable independent lifecycles for infrastructure, core services, and applications.

### Repository Structure
| Repository Name | Scope | Tech Stack |
| :--- | :--- | :--- |
| **`core-platform-infra`** | Shared Cloud Infrastructure | Bicep, Terraform |
| **`core-apis`** | Core Backend Services | .NET 8, EF Core |
| **`core-artifact-processors`** | Background Processing | Azure Functions |
| **`vendor-portal-swa`** | Vendor MDM Frontend | React 19, Vite |
| **`github-policies`** | Governance & CI/CD | GitHub Actions |

## Strategy for Creating GitHub Elements

### 1. Repository Creation
When adding a new component or application:
- **Naming Convention**: `[app-name]-[type]`. Examples: `customer-portal-swa`, `logistics-api`, `billing-worker`.
- **Visibility**: Private (default for internal services).
- **Initialization**: Create as **empty** (no README/gitignore) to allow clean push of local code.

### 2. Branching Strategy
- **`main`**: Production-ready code. Protected branch (require PR, require CI pass).
- **`develop`** (Optional): For integration testing if needed.
- **`feature/*`**: Feature branches for implementation.
- **`fix/*`**: Bug fix branches.

### 3. CI/CD Governance
All repositories must utilize shared workflows from local `github-policies` repo or its remote counterpart.

**Example Usage in `.github/workflows/build.yml`:**
```yaml
name: Build & Test
on: [push, pull_request]

jobs:
  build:
    uses: jplopezinnhunt/github-policies/.github/workflows/dotnet-build.yml@main
    with:
      project_path: 'src/MyProject.csproj'
```

### 4. Code Ownership (CODEOWNERS)
To enforce code review standards, every repository must include a `.github/CODEOWNERS` file.
- **Location**: `.github/CODEOWNERS`
- **Purpose**: Automatically requests reviews from the designated owners when a PR touches their files.
- **Standard**: The `github-policies` repo contains a template. As a baseline, `@jplopezinnhunt` should be the default owner.

### 5. Secrets Management
- **Do not store secrets in GitHub Secrets** if possible.
- Use **Azure Key Vault** referenced by Managed Identity during deployment.
- If GitHub Secrets are needed (e.g., Azure Login Creds), set them at the **Organization Level** in GitHub to share across repos.

## Migration Checklist
- [x] Local directories initialized as git repos.
- [x] Remote origins configured.
- [ ] Initial code pushed to `main`.
- [ ] Branch protection rules configured on GitHub.
