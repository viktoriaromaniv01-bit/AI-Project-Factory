# AI Project Factory

This repository is the home for project requests and working conventions. Each new website or application should live in its own GitHub repository, rather than as a subfolder here.

## Starting a project

Use this template when describing a new project:

```text
Project name:
Goal and intended users:
Pages and key features:
Design preferences or reference assets:
Technology constraints (or no preference):
Deployment target (or undecided):
Repository visibility: private (default) or public
Initial repository: empty or with a README
```

We will clarify unresolved choices before creating a repository or choosing a stack. Unless you request public visibility, new repositories are private by default.

## Working and saving changes

1. Open a work session scoped to the project's repository and confirm the GitHub App/session has write access. Public visibility alone does not grant write access.
2. Make changes on a separate branch, run relevant checks, and open a Pull Request for review instead of writing directly to the default branch.
3. Keep credentials and API keys out of source files. Store required deployment or integration secrets in GitHub Actions/Repository Secrets.

## Project-specific setup

Choose the framework, dependencies, file structure, and validation commands for each project based on its requirements. This factory repository intentionally does not impose a universal stack.