# GitHub Policies & Reusable Workflows

This repository hosts shared GitHub Actions workflows and organizational policies for the Vendor MDM Platform.

## Workflows

### Reusable Workflows
- `reusable-dotnet-build.yml`: Builds and tests .NET projects.
- `reusable-swa-deploy.yml`: Deploys Azure Static Web Apps.
- `reusable-bicep-validate.yml`: Validates Bicep templates.

## Usage

Reference these workflows in other repositories:

```yaml
uses: org/github-policies/.github/workflows/reusable-dotnet-build.yml@main
with:
  dotnet-version: '8.0.x'
```
