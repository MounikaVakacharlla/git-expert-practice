
# Git Practice
<!-- # Problem 1: Implement a feature with proper commits
# Task: Create a login feature with multiple commits
Practice Tasks:

bash
# 1. Create feature branch from develop
git checkout develop
git checkout -b feature/user-authentication

# 2. Make meaningful commits
echo "class UserAuth {" > auth.js
echo "  login() {}" >> auth.js
echo "  logout() {}" >> auth.js
echo "}" >> auth.js
git add auth.js
git commit -m "feat(auth): Add UserAuth class skeleton"

echo "  validateCredentials() {}" >> auth.js
git add auth.js
git commit -m "feat(auth): Add credential validation method"

echo "  generateToken() {}" >> auth.js
git add auth.js
git commit -m "feat(auth): Add JWT token generation"

# 3. View history with different formats
git log --oneline --graph --all --decorate
git log --pretty=format:"%h - %an, %ar : %s"
git log --since="2 days ago" --author="Your Name"

 --Scenario 2: Handling Urgent Bug Fix
bash
# Problem: Production bug needs immediate fix while working on feature
# Task: Stash changes, fix bug, continue feature

# Current state: Working on feature
echo "// Work in progress" >> auth.js
git status  # See unstaged changes

# 1. Stash current work
git stash save "WIP: Authentication feature before bug fix"
git stash list  # View stashes

# 2. Create hotfix branch
git checkout develop
git checkout -b hotfix/login-error

# 3. Fix the bug
echo "// Fixed login error" > fix.js
git add fix.js
git commit -m "hotfix: Resolve login validation error"

# 4. Merge hotfix
git checkout develop
git merge --no-ff hotfix/login-error -m "Merge hotfix/login-error"

# 5. Return to feature and apply stash
git checkout feature/user-authentication
git stash pop  # Apply and remove stash
# OR
git stash apply stash@{0}  # Apply without removing

