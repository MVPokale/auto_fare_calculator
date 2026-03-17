# 📋 Step-by-Step GitHub Deployment Guide

## Method 1: Using GitHub Web Interface (No Git Required) ⭐ RECOMMENDED

### Step 1: Create GitHub Account
- If you don't have one, sign up at https://github.com

### Step 2: Create New Repository
1. Go to https://github.com/new
2. Fill in:
   - **Repository name:** `pune-auto-fare` (or any name)
   - **Description:** "Auto-rickshaw fare calculator for Pune"
   - **Public** ✅ (required for free GitHub Pages)
   - ✅ Check "Add a README file"
3. Click **Create repository**

### Step 3: Upload Files
1. In your repository, click **Add file** → **Upload files**
2. Drag and drop **index.html** from the deployment folder
3. Add commit message: "Initial commit - Auto fare calculator"
4. Click **Commit changes**

### Step 4: Enable GitHub Pages
1. Click **Settings** (top menu in your repo)
2. Scroll down and click **Pages** (left sidebar)
3. Under **Source**:
   - Branch: Select **main**
   - Folder: Select **/ (root)**
4. Click **Save**
5. Wait 1-2 minutes for deployment

### Step 5: Get Your URL
- After a minute, refresh the Pages settings
- You'll see: "Your site is live at https://YOUR-USERNAME.github.io/pune-auto-fare/"
- Click the URL to view your app! 🎉

---

## Method 2: Using Git Command Line

### Prerequisites
```bash
# Install Git if not already installed
# For Ubuntu/Debian:
sudo apt-get install git

# For Mac:
brew install git

# For Windows: Download from https://git-scm.com/
```

### Step 1: Configure Git (First Time Only)
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### Step 2: Initialize Repository
```bash
# Navigate to the deployment folder
cd pune-auto-fare-deploy

# Initialize git
git init

# Add files
git add .

# Commit
git commit -m "Initial commit - Pune Auto Fare Calculator"
```

### Step 3: Create GitHub Repository
1. Go to https://github.com/new
2. Create repository named `pune-auto-fare`
3. Don't initialize with README (keep it empty)

### Step 4: Push to GitHub
```bash
# Add remote (replace YOUR-USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR-USERNAME/pune-auto-fare.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Step 5: Enable GitHub Pages
Same as Method 1, Step 4

---

## Method 3: Deploy to Netlify (Easiest Alternative)

### Option A: Drag & Drop
1. Go to https://app.netlify.com/drop
2. Drag the **index.html** file
3. Get instant URL! 🚀

### Option B: GitHub Integration
1. Push to GitHub (use Method 1 or 2)
2. Go to https://netlify.com
3. Click "New site from Git"
4. Connect your GitHub repository
5. Deploy!

---

## 🔧 Troubleshooting

### Issue: "404 - File not found"
**Solution:** Make sure the file is named `index.html` (not `auto-fare-calculator.html`)

### Issue: "GitHub Pages not showing in Settings"
**Solution:** Repository must be **Public**, not Private

### Issue: "Site not updating"
**Solution:** 
- Wait 2-3 minutes after pushing changes
- Hard refresh browser: `Ctrl + Shift + R` (Windows/Linux) or `Cmd + Shift + R` (Mac)
- Clear browser cache

### Issue: "Permission denied" when pushing
**Solution:** 
- Use HTTPS URL, not SSH
- Or set up SSH keys: https://docs.github.com/en/authentication

---

## 📱 After Deployment

### Share Your App:
- Copy the URL: `https://YOUR-USERNAME.github.io/pune-auto-fare/`
- Share with friends and family
- Works on mobile and desktop
- Can be installed as PWA on mobile

### Update Your App:
1. Edit `index.html` locally
2. In GitHub, click **Upload files** or use Git:
   ```bash
   git add .
   git commit -m "Updated fare calculator"
   git push
   ```
3. Wait 1-2 minutes for changes to deploy

---

## ✅ Verification Checklist

- [ ] Repository created on GitHub
- [ ] File renamed to `index.html`
- [ ] File uploaded to repository
- [ ] GitHub Pages enabled in Settings
- [ ] Waited 2-3 minutes
- [ ] Visited the URL
- [ ] App loads correctly
- [ ] Calculate button works
- [ ] Settings panel opens

---

## 🎉 Success!

Your Pune Auto Fare Calculator is now live and accessible worldwide!

**Next Steps:**
- Add to home screen on mobile
- Share the URL
- Customize rates if needed
- Enjoy! 🛺
