# 🔐 GitHub Authentication Guide

## Quick Fix for Git Push Error

Your commit was successful! Now you just need to authenticate to push to GitHub.

## Option 1: Push with Personal Access Token (Recommended)

### Step 1: Create Personal Access Token

1. Go to: https://github.com/settings/tokens/new
2. **Note**: Give it a name like "Calculator Deployment"
3. **Expiration**: Choose "90 days" or "No expiration"
4. **Scopes**: Check ✅ `repo` (this gives full repository access)
5. Click **"Generate token"** (bottom of page)
6. **COPY THE TOKEN IMMEDIATELY** (you won't see it again!)

### Step 2: Push Your Code

Open your terminal and run:

```bash
git push -u origin main
```

When prompted:
- **Username**: Enter your GitHub username (`rsashank55-alt`)
- **Password**: Paste your Personal Access Token (NOT your GitHub password!)

That's it! 🎉

---

## Option 2: Use GitHub CLI (Alternative)

If you have GitHub CLI installed:

```bash
gh auth login
```

Then:

```bash
git push -u origin main
```

---

## Option 3: Configure Git Credential Helper (Permanent Fix)

To avoid entering credentials every time:

```bash
# Store credentials securely
git config --global credential.helper osxkeychain

# Then push
git push -u origin main
```

---

## ✅ Verify Your Push

After pushing, check your GitHub repository:
https://github.com/rsashank55-alt/calculator

You should see all your files there!

---

## 🔄 Future Pushes

Once set up, you can simply use:

```bash
git add .
git commit -m "Your message"
git push
```

---

**Need Help?** Check: https://docs.github.com/en/authentication

