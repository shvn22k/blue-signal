# GitHub Setup Guide

Follow these commands to push your BlueSignal project to GitHub.

## 🚀 Initial Setup

### 1. Initialize Git Repository (if not already initialized)

```bash
# Navigate to project root
cd C:\Projects\blue-signal

# Initialize git (if not already done)
git init
```

### 2. Add All Files

```bash
# Add all files to staging
git add .

# Check what will be committed
git status
```

### 3. Create Initial Commit

```bash
git commit -m "Initial commit: BlueSignal flood response platform"
```

### 4. Create Repository on GitHub

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **+** icon in the top right corner
3. Select **New repository**
4. Name it: `blue-signal` (or your preferred name)
5. Set visibility (Public or Private)
6. **DO NOT** initialize with README, .gitignore, or license (we already have these)
7. Click **Create repository**

### 5. Add Remote and Push

```bash
# Add your GitHub repository as remote (replace USERNAME with your GitHub username)
git remote add origin https://github.com/USERNAME/blue-signal.git

# Verify remote was added
git remote -v

# Push to GitHub (first time)
git push -u origin main
```

**Note:** If your default branch is `master` instead of `main`, use:
```bash
git push -u origin master
```

Or rename your branch:
```bash
git branch -M main
git push -u origin main
```

## 📤 Making Future Updates

After making changes to your code:

```bash
# Check what files changed
git status

# Add specific files or all changes
git add .

# Or add specific files
git add README.md backend/app.py

# Commit changes
git commit -m "Your commit message describing the changes"

# Push to GitHub
git push
```

## 🔄 Common Git Commands

### Check Status
```bash
git status
```

### View Changes
```bash
git diff                    # See unstaged changes
git diff --staged          # See staged changes
git log                    # View commit history
```

### Undo Changes
```bash
# Unstage files (keep changes)
git reset HEAD <file>

# Discard changes in working directory (careful!)
git checkout -- <file>

# Discard all uncommitted changes
git reset --hard HEAD
```

### Branch Management
```bash
# Create new branch
git checkout -b feature/new-feature

# Switch branches
git checkout main

# View all branches
git branch

# Merge branch
git checkout main
git merge feature/new-feature
```

### Update Remote URL (if needed)
```bash
# View current remote
git remote -v

# Update remote URL
git remote set-url origin https://github.com/USERNAME/new-repo-name.git
```

## 🔐 Using SSH Instead of HTTPS

If you prefer SSH authentication:

```bash
# Generate SSH key (if you don't have one)
ssh-keygen -t ed25519 -C "your_email@example.com"

# Add SSH key to GitHub (copy the public key from ~/.ssh/id_ed25519.pub)
# Then use SSH URL:
git remote set-url origin git@github.com:USERNAME/blue-signal.git
```

## ✅ Troubleshooting

### Authentication Issues
If you get authentication errors:
- Use GitHub Personal Access Token instead of password
- Or set up SSH keys
- Or use GitHub Desktop application

### Push Rejected
If push is rejected:
```bash
# Pull latest changes first
git pull origin main

# Resolve any conflicts, then push again
git push
```

### Wrong Remote URL
```bash
# Remove wrong remote
git remote remove origin

# Add correct remote
git remote add origin https://github.com/USERNAME/blue-signal.git
```

## 📋 Pre-Push Checklist

Before pushing to GitHub, ensure:

- [ ] API keys are removed or set to placeholders (already done!)
- [ ] Database file (`*.db`) is in `.gitignore` (already included)
- [ ] Sensitive information is not committed
- [ ] `.env` files are in `.gitignore` (already included)
- [ ] Node modules are in `.gitignore` (already included)
- [ ] Python cache files (`__pycache__/`) are ignored (already included)
- [ ] README is complete and accurate
- [ ] Code is clean and ready for public viewing

Your `.gitignore` file already covers most of these! ✅

