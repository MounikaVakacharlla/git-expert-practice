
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
 PHASE 2: Advanced Branching & Merging
Scenario 3: Complex Merge with Conflicts
bash
# Setup conflict scenario
git checkout develop
echo "console.log('Main app v1');" > app.js
git add app.js
git commit -m "Add app.js with v1"

git checkout -b feature/payment-integration
echo "function processPayment() {}" > payment.js
git add payment.js
git commit -m "feat(payment): Add payment processing"
echo "console.log('Payment feature');" >> app.js
git add app.js
git commit -m "Update app.js with payment feature"

git checkout develop
echo "console.log('Main app v2');" > app.js
git add app.js
git commit -m "Update app.js on develop"

# Problem: Merge feature with conflicts
git merge feature/payment-integration
# CONFLICT in app.js

# Expert resolution techniques:
# 1. Use mergetool
git mergetool  # Configure with: git config merge.tool vscode

# 2. Manual resolution with strategy
git merge --abort  # Start over
git merge -X theirs feature/payment-integration  # Auto-resolve using theirs
git merge -X ours feature/payment-integration    # Auto-resolve using ours

# 3. Advanced conflict resolution
git checkout --ours app.js     # Keep our version
git checkout --theirs app.js   # Keep their version
git add app.js
git commit
Scenario 5: Finding Bugs with Git Bisect
bash
# Problem: Bug introduced somewhere in last 50 commits
# Task: Use binary search to find the culprit

# Create bug history
for i in {1..50}; do
  if [ $i -eq 25 ]; then
    echo "// BUG: Off by one error" > buggy.js
  else
    echo "// Working code" > buggy.js
  fi
  git add buggy.js
  git commit -m "Commit $i"
done

# Expert bug hunting:
git bisect start
git bisect bad HEAD  # Current version is bad
git bisect good HEAD~50  # 50 commits ago was good

# Git will checkout middle commit
# Test if bug exists:
# If bug exists: git bisect bad
# If bug fixed: git bisect good

# Automate bisect with script
git bisect run node test-script.js

# When found, examine the culprit
git show <culprit-hash>
git bisect reset  # End bisect session
Scenario 6: Git Reflog Recovery
bash
# Problem: Accidentally lost commits or branches
# Task: Recover lost work using reflog

# Create lost work
git checkout -b experiment
echo "// Groundbreaking feature" > lost.js
git add lost.js
git commit -m "experiment: Amazing new feature"
git checkout develop
git branch -D experiment  # Delete branch (commits "lost")

# Expert recovery:
git reflog  # Find the lost commit
git checkout <lost-commit-hash>
git branch recovered-experiment  # Create branch at lost commit

# Recover dropped stash
git stash drop  # Oops, lost stash
git fsck --unreachable | grep commit  # Find unreachable commits
git show <unreachable-hash>
