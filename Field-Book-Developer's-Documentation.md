# Contribution Guidelines

# Development Environments

# Codebase Structure

## .github/workflows (Automated Builds)

The workflows in this directory are used to automate the building and releasing of Field Book apks. They are automatically triggered on pull requests to the main branch (do-pr-prerelease), pushes to the main branch (do-github-release), and branch deletion (do-artifacts-cleanup).

![Fieldbook-git-actions drawio](https://github.com/PhenoApps/Field-Book/assets/11297346/6ddaf04e-06e1-469a-bbbc-210223a2a720)

## docs/ (User Documentation)

The reStructuredText (.rst) files and images in this directory on the `docs` branch are used to assemble the user documentation. Anytime they are updated, a new Read the Docs build is generated and published to [docs.fieldbook.phenoapps.org](https://docs.fieldbook.phenoapps.org/en/docs/)

# Style Guide

# Testing and Debugging

# Code Review and Merging