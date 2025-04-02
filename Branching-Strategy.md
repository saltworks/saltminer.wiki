# Git Branching Strategy

## Overview

This document outlines our standard Git branching strategy. We utilize a structured approach with specific branch types and workflows to ensure code quality, maintainability, and reliable releases.

## Branch Structure

Our repository maintains the following primary branches:

- **`main`** - Production-ready code that represents released versions
- **`develop`** - Integration branch for ongoing development work
- **`release/*`** - Used to develop a specific branch the result of which is a Release Candidate or alpha version
- **`feature/*`** - Feature-specific branches for new development
- **`hotfix/*`** - Emergency fixes for production or development issues

```
main    --------o--------o------------o-----------o----->
                 \        \            \           \
develop  --o-----o---o----o----o-------o------o----o--->
           \     \       / \           /      /     
release  --o--o---------/----o--o--o-/
                 \       /
feature   --o--o--\-----/      
                                          /          
hotfix                                   /           
                                        --o--o       
```

## Branch Types

### Main Branch (`main`)

- Represents the official release history
- Each commit on main corresponds to a production release
- All commits are tagged with version numbers (e.g., v1.0.0)
- No direct commits allowed; changes come only from `develop` or `hotfix` branches

### Development Branch (`develop`)

- Contains the latest delivered development changes for the next release
- Integration branch for completed features
- May be unstable at times but should always be working toward a stable release
- No direct commits except for minor changes and documentation

### Release Branches (`release/*`)

- Always branch from: `develop`
- Always merge back into: `develop`
- Naming convention: `release/xx.xx.xx`
- Represents development of new release or significant enhancements
- Should last thru the development of an individual release
- Must be merged using pull requests with code review


### Feature Branches (`feature/*`)

- Always branch from: `release/*`
- Always merge back into: `release/*`
- Naming convention: `feature/feature-name`
- Represents development of new features or significant enhancements
- Should be short-lived when possible
- Must be merged using pull requests with code review



### Hotfix Branches (`hotfix/*`)

- May branch from: `main` (for production fixes) or `develop` (for critical pre-release fixes)
- Must merge to: both `main` AND `develop` (and current release branch if applicable)
- Naming convention: `hotfix/issue-description` or `hotfix/issue-id`
- Used for urgent bug fixes that cannot wait for the next planned release
- Should be very focused and address only the specific issue
- When completed, must be tagged on `main` if it results in a version increment

## Workflow

### Feature Development

1. Create a feature branch from `develop`:
   ```
   git checkout develop
   git pull
   git checkout -b feature/my-feature
   ```

2. Work on your feature, committing changes regularly:
   ```
   git add .
   git commit -m "Meaningful commit message"
   ```

3. Push your feature branch to the remote repository:
   ```
   git push -u origin feature/my-feature
   ```

4. When complete, create a pull request to merge into `develop`
5. After code review and approval, merge the feature branch into `develop`

### Release Process

1. When `develop` contains all features for a release, create a release tag:
   ```
   git checkout develop
   git pull
   git checkout main
   git merge develop
   git tag -a v1.0.0 -m "Version 1.0.0"
   git push origin main --tags
   ```

2. Ensure `develop` is also up-to-date:
   ```
   git checkout develop
   git merge main
   git push origin develop
   ```

### Hotfix Process

1. Create a hotfix branch from the relevant branch (`main` for production fixes, `develop` for pre-release fixes):
   ```
   git checkout main  # or develop
   git pull
   git checkout -b hotfix/critical-bug
   ```

2. Implement and test the fix:
   ```
   git add .
   git commit -m "Fix critical bug"
   ```

3. Merge the hotfix into `main` (if it was a production fix) and create a new version tag:
   ```
   git checkout main
   git merge hotfix/critical-bug
   git tag -a v1.0.1 -m "Version 1.0.1"
   git push origin main --tags
   ```

4. Always merge the hotfix into `develop` as well:
   ```
   git checkout develop
   git merge hotfix/critical-bug
   git push origin develop
   ```

5. Delete the hotfix branch:
   ```
   git branch -d hotfix/critical-bug
   git push origin --delete hotfix/critical-bug
   ```

## Tagging and Versioning

- We follow [[Semantic Versioning](https://semver.org/)](https://semver.org/) (MAJOR.MINOR.PATCH)
- Every release on `main` must be tagged with a version number
- Tags should be annotated tags, not lightweight tags
- Creating a tag:
  ```
  git tag -a v1.0.0 -m "Version 1.0.0"
  git push origin --tags
  ```

## Best Practices

1. Commit often with clear, descriptive messages
2. Pull the latest changes before creating new branches
3. Regularly merge `develop` into long-running feature branches to reduce merge conflicts
4. Delete branches after they are merged
5. Never force push to `main` or `develop`
6. Always create pull requests for code review before merging feature and hotfix branches
7. Use rebasing to maintain a clean history when appropriate
8. Write good commit messages that explain the "why" not just the "what"

## Troubleshooting

- **Merge conflicts**: Resolve conflicts by merging `develop` into your feature branch first
- **Incorrect branch**: If you committed to the wrong branch, use `git cherry-pick` to apply changes to the correct branch
- **Emergency rollback**: In case of critical issues, revert to a previous tag using `git checkout v1.0.0`

## Tools & Integrations

- Use GitHub Pull Requests for code review
- Configure branch protection rules for `main` and `develop` to prevent direct pushes
- Set up CI/CD pipelines to run on feature branches and deployment pipelines for tagged releases