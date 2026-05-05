# Git Strategy and Branching Workflow

## Overview
This page explains the Git and GitHub workflow used during our development of the flight booking project. The aim of the strategy was to support collaborative development, reduce the risk of breaking stable code, and provide a clear history of how features were implemented over time.

## Objectives of the Git Strategy
The Git workflow was designed to:
- have a simulation develop branch
- keep the main development line stable
- allow multiple features to be worked on at the same time
- reduce merge conflicts where possible
- make it easier to test and review changes before combining them
- provide a clear commit history showing how the project evolved

This approach supported both individual development and team collaboration.

## Branching Approach
The project used a branch-based workflow.

### Main branches
The most important branches were:

- `develop`  
  Used as the main shared integration branch during active development. New features were generally merged into this branch after being implemented and tested.

- feature branches  
  Used for individual features, fixes, or experiments. These were created from `develop` and worked on separately before being merged back.

Examples of branch names used in the project included:
- `filling-table`
- `frontend-tests`
- `Logistics`
- `Furnishings`

These names reflected the area of work being completed during that stage of development.

## Why Branches Were Used
Branches were useful because they allowed features to be developed in isolation without immediately affecting the shared codebase.

Benefits included:
- unfinished work did not need to be placed directly onto the shared branch
- different areas of the project could be worked on in parallel
- risky or experimental changes could be tested separately
- it was easier to roll back or abandon a feature if needed

This was especially useful in a project that included both frontend and backend work, as some changes were more complex or likely to cause regressions.

## Typical Workflow
A common development workflow looked like this:

### 1. Update the shared branch
Before starting a new feature, the latest version of `develop` was pulled.

Example:
```bash
git checkout develop
git pull origin develop
```

### 2. Create a new branch
A feature branch was then created from the updated `develop` branch.

Example:
```bash
git checkout -b feature/new-improvement
```

### 3. Make changes and commit regularly
Work was completed on the feature branch, with commits used to record progress and keep the history understandable.

### 4. Push the branch to GitHub
Once the work was ready or needed to be shared, the branch was pushed to GitHub.

Example:
```bash
git push -u origin feature/new-improvement
```

### 5. Merge back into develop
After testing and review, the completed branch could be merged back into `develop`.

This helped ensure that shared development stayed organised.

## Commit Strategy
Commits were used to record meaningful development steps rather than only saving everything at the end.

A good commit aimed to:
- describe one logical change
- be short but clear
- make the project history easier to understand later

Examples of commit message styles used included:
- `Adding Tests`
- `Finalising the changes for the map`
- `Improve customer bookings hub and loyalty rewards experience`
- `Implemeting DB-Backed booking flow`

Using descriptive commit messages helped show how the project developed over time.

## Collaboration Benefits
The branch strategy supported teamwork in several ways.

### Parallel development
Different team members could work on separate branches at the same time without immediately interfering with each other’s work.

### Reduced risk
Features were built and tested before being merged, which reduced the chance of unstable code affecting the wider project.

### Easier recovery
If a branch turned out not to be useful, it could simply be abandoned or deleted without damaging the shared codebase.

### Better traceability
Branches and commits made it easier to track who implemented which feature and when it was added.

## Example Use in This Project
The Git strategy was particularly useful for this project because the system grew in layers, including:
- database-backed booking logic
- admin reporting and management features
- loyalty and rewards
- route map functionality
- frontend testing
- backend testing
- seeded demo data
- wiki and documentation work

These features were often substantial enough to justify their own branches, which made development safer and easier to manage.

## Issues Encountered
Like most branch-based workflows, this approach still had some challenges.

Examples included:
- remembering to pull the latest `develop` before creating or updating a branch
- resolving merge conflicts when two branches touched similar files
- managing branches that became outdated over time
- deciding when to keep experimenting on a branch versus starting a clean new one

These are normal issues in collaborative Git workflows and were handled as part of the development process.

## Lessons Learned
A few important lessons came from using Git throughout the project:

- branching early is safer than editing directly on a shared branch
- smaller, focused branches are easier to merge than large mixed-purpose ones
- descriptive commit messages make the project much easier to explain later
- pulling from `develop` regularly helps reduce merge conflict risk
- pushing branches to GitHub frequently provides backup and makes collaboration easier

## Future Improvements
If the workflow were extended further, possible improvements could include:
- stricter naming conventions for feature branches
- more formal pull request review before merging
- CI checks on branches before merge
- branch protection rules on key branches
- linking GitHub issues more explicitly to commits and branches

