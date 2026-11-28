# GitHub Pages Setup Guide

Follow these steps to get your Technical Communication notes live on GitHub Pages.

## Step 1: Create a GitHub Repository

1. Go to [GitHub.com](https://github.com) and sign in
2. Click the **+** icon in the top-right corner
3. Select **New repository**
4. Fill in the details:
   - **Repository name**: `tc-notes` (or any name you like)
   - **Description**: "My Technical Communication learning notes"
   - **Visibility**: Choose Public (required for free GitHub Pages)
   - **DON'T** initialize with README, .gitignore, or license (we already have these)
5. Click **Create repository**

## Step 2: Connect Your Local Folder to GitHub

Open **Git Bash** or **Command Prompt** in your folder and run these commands:

```bash
# Navigate to your folder (if not already there)
cd "C:\Users\zeesh\Desktop\Technical Communication"

# Check current status
git status

# Add all files
git add .

# Create your first commit
git commit -m "Initial commit: Mobile-first TC learning site"

# Connect to your GitHub repository
# Replace YOUR_USERNAME with your actual GitHub username
git remote add origin https://github.com/YOUR_USERNAME/tc-notes.git

# Check the connection
git remote -v

# Push your code to GitHub
git push -u origin main
```

**If you get an error about 'main' branch not existing**, run:
```bash
git branch -M main
git push -u origin main
```

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top menu)
3. Click **Pages** in the left sidebar
4. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**
6. Wait 1-2 minutes for deployment

Your site will be live at:
```
https://YOUR_USERNAME.github.io/tc-notes/
```

## Step 4: Daily Updates

Whenever you add new content to `index.html`:

```bash
# Navigate to your folder
cd "C:\Users\zeesh\Desktop\Technical Communication"

# Add changes
git add .

# Commit with a descriptive message
git commit -m "Day 5: Added grammar rules and new vocabulary"

# Push to GitHub
git push
```

Your changes will be live in 1-2 minutes!

## Troubleshooting

### "Permission denied" or authentication error
Run this to authenticate:
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Then use a Personal Access Token instead of password:
1. Go to GitHub Settings → Developer settings → Personal access tokens
2. Generate a new token with `repo` scope
3. Use the token as your password when pushing

### "Remote origin already exists"
Remove and re-add:
```bash
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/tc-notes.git
```

### Site not updating after push
- Check GitHub Actions tab for build status
- Clear browser cache (Ctrl + F5)
- Wait 2-3 minutes for deployment

## Quick Reference

```bash
# Daily workflow
cd "C:\Users\zeesh\Desktop\Technical Communication"
git add .
git commit -m "Brief description of changes"
git push

# Check status
git status

# View commit history
git log --oneline

# Undo last commit (before push)
git reset --soft HEAD~1
```

## Tips

- Commit often with clear messages
- Always `git pull` before making changes if you edit from multiple devices
- Use GitHub's web editor for quick mobile edits
- Your site URL is bookmarkable - save it for easy access!

Need help? Check [GitHub Pages documentation](https://docs.github.com/en/pages)
