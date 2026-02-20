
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
 PHASE 4: Advanced Workflows
Scenario 7: Cherry-pick Strategies
bash
# Problem: Need specific commits from different branches
# Task: Cherry-pick bug fixes to multiple releases

# Setup multiple releases
git checkout -b release/v1.0
echo "v1.0" > version.txt
git add version.txt
git commit -m "Release v1.0"

git checkout -b release/v1.1
echo "v1.1" > version.txt
git add version.txt
git commit -m "Release v1.1"

git checkout -b release/v2.0
echo "v2.0" > version.txt
git add version.txt
git commit -m "Release v2.0"

# Create bug fix
git checkout develop
git checkout -b bugfix/critical-security
echo "// Security patch" > security.js
git add security.js
git commit -m "fix(security): Critical authentication bypass"

# Expert cherry-pick workflow:
# 1. Cherry-pick to all releases
git checkout release/v1.0
git cherry-pick -x bugfix/critical-security  # -x adds reference

git checkout release/v1.1
git cherry-pick -x bugfix/critical-security

git checkout release/v2.0
git cherry-pick -x bugfix/critical-security

# 2. Cherry-pick range of commits
git cherry-pick feature/login~3..feature/login

# 3. Cherry-pick with strategy
git cherry-pick --strategy=recursive -X theirs <commit-hash>
Scenario 8: Complex Submodule Management
bash
# Problem: Managing projects with dependencies
# Task: Add, update, and fix submodule issues

# Create submodule
git submodule add https://github.com/example/library.git libs/library
git submodule status

# Update submodules recursively
git submodule foreach git pull origin main
git submodule update --init --recursive

# Fix detached HEAD in submodules
cd libs/library
git checkout main
git pull
cd ../..
git add libs/library
git commit -m "chore(deps): Update library to latest"

# Submodule troubleshooting:
# If submodule path is dirty:
git submodule foreach --recursive git reset --hard
git submodule update --init --recursive --force
PHASE 5: Real-world Scenarios
Scenario 9: Release Management
bash
# Problem: Prepare and manage software release
# Task: Version bump, changelog, tags, and release branch

# Start from develop
git checkout develop

# Create release branch
git checkout -b release/2.1.0

# Version bump
echo "2.1.0" > VERSION
git add VERSION
git commit -m "chore(release): Bump version to 2.1.0"

# Generate changelog
git log --pretty=format:"* %s (%h)" `git describe --tags --abbrev=0`..HEAD > CHANGELOG.md
git add CHANGELOG.md
git commit -m "docs(changelog): Update for 2.1.0"

# Create annotated tag
git tag -a v2.1.0 -m "Release version 2.1.0"
git push --tags

# Merge back to develop and main
git checkout main
git merge --no-ff release/2.1.0 -m "Merge release/2.1.0"

git checkout develop
git merge --no-ff release/2.1.0 -m "Merge release/2.1.0 back to develop"

git branch -d release/2.1.0
Scenario 10: Git Hooks for Quality Control
bash
# Problem: Ensure code quality before commits
# Task: Create pre-commit hooks

# Navigate to hooks
cd .git/hooks

# Create pre-commit hook
cat > pre-commit << 'EOF'
#!/bin/sh
# Prevent commit of debug statements
if grep -r "console.log\|debugger" --include="*.js" ..; then
    echo "Error: Remove debug statements before commit"
    exit 1
fi

# Check for TODO comments
if grep -r "TODO" --include="*.js" ..; then
    echo "Warning: Contains TODO comments"
    # Allow commit but warn
fi

# Run tests
npm test || exit 1
EOF

chmod +x pre-commit

# Create prepare-commit-msg hook for ticket numbers
cat > prepare-commit-msg << 'EOF'
#!/bin/sh
COMMIT_MSG_FILE=$1
COMMIT_SOURCE=$2

if [ "$COMMIT_SOURCE" = "message" ]; then
    BRANCH_NAME=$(git rev-parse --abbrev-ref HEAD)
    TICKET_NUMBER=$(echo $BRANCH_NAME | grep -oE '[A-Z]+-[0-9]+')

    if [ ! -z "$TICKET_NUMBER" ]; then
        echo "[$TICKET_NUMBER] $(cat $COMMIT_MSG_FILE)" > $COMMIT_MSG_FILE
    fi
fi
EOF

chmod +x prepare-commit-msg
🚨 PHASE 6: Troubleshooting Nightmares
Scenario 11: Repository Corruption Recovery
bash
# Problem: Git repository corrupted
# Task: Diagnose and repair

# Simulate corruption
rm -rf .git/refs/heads/develop

# Diagnosis:
git fsck  # Check repository integrity
git status  # See errors

# Recovery:
# 1. Find lost branches from reflog
git reflog | grep checkout

# 2. Recover using reflog
git checkout -b recovered-branch <commit-hash>

# 3. If objects are corrupted
git unpack-objects < .git/objects/pack/*.pack
git gc --aggressive

# 4. Last resort: Clone fresh and reapply unpushed commits
git clone . ../repo-backup
cd ../repo-backup
git format-patch -k --stdout <last-good-commit>..HEAD | git am -3 -k
Scenario 12: Interactive Rebase Nightmares
bash
# Problem: Interactive rebase gone wrong, need recovery

# Start risky rebase
git rebase -i HEAD~10

# Oops, made mistakes and want to abort
git rebase --abort  # If still in rebase

# If rebase completed but wrong
git reflog  # Find pre-rebase state
git reset --hard HEAD@{20}  # Restore to before rebase

# Cherry-pick specific commits from rebased branch
git cherry-pick <original-commit-hashes>
Scenario 13: Merge Hell Resolution
bash
# Problem: Complex merge with hundreds of conflicts
# Task: Systematic resolution approach

# Create merge nightmare
git checkout -b feature/huge-changes
# Make many changes across many files
for i in {1..100}; do
  echo "change $i" > file$i.js
  git add file$i.js
done
git commit -m "feat: Massive refactor"

git checkout develop
for i in {1..100}; do
  echo "develop change $i" > file$i.js
  git add file$i.js
done
git commit -m "chore: Develop updates"

# Expert merge strategy:
git checkout develop
git merge --no-commit --no-ff feature/huge-changes

# 1. Use git checkout with paths to resolve strategically
git checkout --ours file1.js  # Keep develop version
git checkout --theirs file2.js  # Keep feature version

# 2. Use merge strategies per file
git merge-file --ours file3.js base.js file3.js

# 3. Use git mergetool for visual resolution
git mergetool -t vscode

# 4. Resume merge after partial resolution
git add .
git commit
📊 PHASE 7: Performance & Optimization
Scenario 14: Large Repository Optimization
bash
# Problem: Repository too slow, too large
# Task: Optimize and clean

# Analyze repository size
git count-objects -vH
git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | awk '/^blob/ {print $4, $3}' | sort -n

# Find and remove large files from history
git filter-branch --tree-filter 'rm -f large_file.zip' HEAD
# OR using BFG Repo-Cleaner
java -jar bfg.jar --delete-files large_file.zip

# Optimize repository
git gc --aggressive --prune=now
git repack -a -d --depth=250 --window=250

# Reclone with shallow depth for CI
git clone --depth 1 https://github.com/user/repo.git
git fetch --depth 100  # Gradually deepen
Scenario 15: Git Aliases for Productivity
bash
# Problem: Typing long commands repeatedly
# Task: Create productivity aliases

# Configure global aliases
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual '!gitk'

# Advanced aliases
git config --global alias.graph "log --graph --pretty=format:'%C(yellow)%h%C(cyan)%d%Creset %s %C(white)- %an, %ar%Creset'"
git config --global alias.cleanup "!git branch --merged | grep -v '\\*' | xargs -n 1 git branch -d"
git config --global alias.wip '!git add . && git commit -m "WIP"'
git config --global alias.undo 'reset --soft HEAD~1'
git config --global alias.changes '!git log --oneline --decorate --graph $1..$2'

# Use aliases
git graph
git cleanup
🔥 PHASE 8: Emergency Procedures
Scenario 16: Accidental Push to Wrong Branch
bash
# Problem: Pushed to main instead of feature branch
# Task: Undo remote changes safely

# Situation: Accidentally pushed to main
git push origin main

# Solution 1: Force push correct state (if team allows)
git push origin feature/correct-branch
git push origin main --force-with-lease  # Safer than --force

# Solution 2: Revert remote commits
git revert --no-commit HEAD~3..HEAD
git commit -m "revert: Undo accidental pushes"
git push origin main

# Solution 3: Interactive rebase and force push
git rebase -i HEAD~5  # Remove bad commits
git push origin main --force-with-lease
Scenario 17: Recovering Deleted Tags
bash
# Problem: Someone deleted important tags
# Task: Recover from reflog or remote

# Tags "deleted"
git tag -d v1.0.0

# Recovery:
# 1. If pushed, fetch with tags
git fetch --tags

# 2. If local but deleted, check reflog
git reflog --tags
git tag v1.0.0 <commit-hash>

# 3. If remote deleted, find from other clones
git ls-remote --tags origin
git fetch origin refs/tags/v1.0.0:refs/tags/v1.0.0
🎓 PHASE 9: Expert Interview Practice
Scenario 18: Git Workflow Design
bash
# Problem: Design Git workflow for 100+ developers
# Task: Implement and document branching strategy

# Create workflow documentation
cat > GIT_WORKFLOW.md << 'EOF'
# Git Workflow for Large Teams

## Branch Structure
- main: Production-ready code
- develop: Integration branch
- feature/*: New features
- release/*: Release preparation
- hotfix/*: Production fixes

## Rules
1. No direct commits to main/develop
2. Pull requests require 2 approvals
3. All commits must be signed
4. Linear history required

## Commands
git checkout -b feature/PROJ-123-description develop
# ... work ...
git rebase -i develop  # Clean up
git push origin feature/PROJ-123-description
EOF

# Implement hooks to enforce rules
cat > .git/hooks/pre-push << 'EOF'
#!/bin/sh
# Prevent direct pushes to main/develop
protected_branches="main develop"
for branch in $protected_branches; do
  if echo "$branch" | grep -q "$1"; then
    echo "Direct pushes to $branch are not allowed"
    exit 1
  fi
done
EOF
chmod +x .git/hooks/pre-push
Scenario 19: Git Internals Understanding
bash
# Problem: Need to understand Git internals for debugging
# Task: Explore .git directory

# Explore Git objects
find .git/objects -type f
git cat-file -t <object-hash>
git cat-file -p <object-hash>

# View tree structure
git ls-tree HEAD
git ls-tree -r HEAD

# Explore commits
git show <commit-hash>
git log --format=raw -1

# Create object manually
echo "test content" | git hash-object -w --stdin
git cat-file -p <new-hash>

# View refs
cat .git/refs/heads/*
cat .git/HEAD
git symbolic-ref HEAD
Scenario 20: Custom Git Commands
bash
# Problem: Create custom Git commands for team
# Task: Write Git scripts

# Create git-team-status command
cat > /usr/local/bin/git-team-status << 'EOF'
#!/bin/bash
# Show team members' recent activity

echo "Team Activity Last 24 Hours:"
echo "============================"

for author in "Alice" "Bob" "Charlie"; do
  echo -e "\n$author:"
  git log --author="$author" --since="24 hours ago" \
    --pretty=format:"  %h - %s" --no-merges
done
EOF
chmod +x /usr/local/bin/git-team-status

# Use it
git team-status

# Create git-sprint-report
cat > /usr/local/bin/git-sprint-report << 'EOF'
#!/bin/bash
# Generate sprint report

since_date=${1:-"7 days ago"}

echo "Sprint Report ($since_date to now)"
echo "=================================="
echo -e "\nCommits:"
git log --oneline --since="$since_date" --no-merges

echo -e "\nFiles Changed:"
git diff --stat @{$since_date}

echo -e "\nTop Contributors:"
git shortlog -sn --since="$since_date"
EOF
chmod +x /usr/local/bin/git-sprint-report
📋 PHASE 10: Troubleshooting Cheatsheet
Common Problems & Solutions
bash
# Problem: "detached HEAD" state
git checkout -b temp-branch  # Create branch to save work
git checkout main
git merge temp-branch

# Problem: "failed to push some refs"
git pull --rebase origin main  # Rebase instead of merge
git push origin feature/branch

# Problem: "You are not currently on a branch"
git checkout -b recovered-branch

# Problem: "Permission denied (publickey)"
ssh-keygen -t rsa -b 4096 -C "email@example.com"
cat ~/.ssh/id_rsa.pub  # Add to GitHub/GitLab

# Problem: "Your branch is ahead of 'origin/main' by X commits"
git reset --hard origin/main  # Discard local commits
# OR
git push origin main  # Push local commits

# Problem: "There is no tracking information"
git branch --set-upstream-to=origin/main main

# Problem: "Unable to create '.../.git/index.lock': File exists"
rm -f .git/index.lock

# Problem: "RPC failed; curl 56 OpenSSL SSL_read"
git config http.postBuffer 524288000  # Increase buffer
🎯 Final Practice Exercise: Real Project Simulation
bash
# Complete project simulation with all concepts

# 1. Initialize project
mkdir real-project
cd real-project
git init
git checkout -b develop

# 2. Setup basic structure
mkdir src tests docs
echo "# Project" > README.md
echo "node_modules/" > .gitignore
git add .
git commit -m "Initial project structure"

# 3. Feature 1: Authentication (with mistakes)
git checkout -b feature/auth
echo "// Auth code" > src/auth.js
git add src/auth.js
git commit -m "Add auth"

# Oops, forgot tests
echo "// Auth tests" > tests/auth.test.js
git add tests/auth.test.js
git commit --amend -m "feat(auth): Complete authentication with tests"

# 4. Hotfix needed
git checkout develop
git checkout -b hotfix/critical
echo "// Critical fix" > fix.js
git add fix.js
git commit -m "hotfix: Critical security patch"
git checkout develop
git merge --no-ff hotfix/critical
git branch -d hotfix/critical

# 5. Continue feature with rebase
git checkout feature/auth
git rebase develop

# 6. Prepare release
git checkout develop
git checkout -b release/1.0.0
echo "1.0.0" > VERSION
git add VERSION
git commit -m "chore(release): 1.0.0"
git tag -a v1.0.0 -m "Release version 1.0.0"

# 7. Merge release
git checkout main
git merge --no-ff release/1.0.0
git checkout develop
git merge --no-ff release/1.0.0

# 8. Clean up
git branch -d release/1.0.0
git branch -d feature/auth

# 9. View final history
git log --graph --oneline --all --decorate
