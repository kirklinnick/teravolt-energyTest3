# 🚀 GitHub Pages Deployment Guide

Follow these steps to publish your TeraVolt Energy website online for free!

---

## Step 1: Create a GitHub Account

1. Go to https://github.com
2. Click **"Sign up"**
3. Create your account (username, email, password)
4. Verify your email address

---

## Step 2: Create a New Repository

1. Once logged in, click the **"+"** icon in the top right
2. Select **"New repository"**
3. Fill in the details:
   - **Repository name**: `teravolt-energy` (or any name you prefer)
   - **Description**: "Modern TeraVolt Energy Website"
   - **Public** or **Private** (Public is required for free GitHub Pages)
   - ✅ Check **"Add a README file"** (optional, we already have one)
4. Click **"Create repository"**

---

## Step 3: Upload Your Files

### Option A: Drag & Drop (Easiest)

1. In your new repository, click **"Add file"** → **"Upload files"**
2. Open your `primeMagicC` folder on your computer
3. **Select ALL the HTML files**:
   - home.html
   - metes.html
   - teravolt-virtual-office.html
   - store.html
   - news.html
   - about.html
   - contact.html
   - blog.html
   - index.html
   - dashboard.html
   - tvnrg-editable.html
4. Also upload:
   - README.md
   - .gitignore
5. **Drag and drop** all these files into GitHub
6. Add commit message: "Initial commit - TeraVolt Energy website"
7. Click **"Commit changes"**

### Option B: Using Git (Advanced)

```bash
# Navigate to your project folder
cd /Users/nicholaskirklin/Downloads/primeMagicC

# Initialize git
git init

# Add all files
git add *.html README.md .gitignore

# Commit
git commit -m "Initial commit - TeraVolt Energy website"

# Add remote (replace YOUR-USERNAME and YOUR-REPO)
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git

# Push to GitHub
git branch -M main
git push -u origin main
```

---

## Step 4: Enable GitHub Pages

1. In your repository, click **"Settings"** (top right, gear icon)
2. Scroll down and click **"Pages"** in the left sidebar
3. Under **"Source"**:
   - Select **"Deploy from a branch"**
   - Branch: **"main"**
   - Folder: **"/ (root)"**
4. Click **"Save"**
5. Wait 1-2 minutes for deployment

---

## Step 5: Get Your Live URL

1. Refresh the Settings → Pages page
2. You'll see: **"Your site is live at https://YOUR-USERNAME.github.io/teravolt-energy/"**
3. Click the link to visit your live website! 🎉

---

## 🎯 Your Website is Now Live!

Share the URL with anyone:
```
https://YOUR-USERNAME.github.io/teravolt-energy/
```

---

## 📝 Updating Your Website

Whenever you make changes:

1. Go to your repository on GitHub
2. Click on the file you want to edit
3. Click the **pencil icon** (Edit)
4. Make your changes
5. Scroll down and click **"Commit changes"**
6. Your site will update automatically in 1-2 minutes!

---

## 🔧 Troubleshooting

### Site not loading?
- Wait 2-3 minutes after enabling GitHub Pages
- Make sure repository is **Public** (not Private)
- Check that index.html exists in the root folder

### Broken navigation?
- All HTML files should be in the root folder (not in subfolders)
- File names are case-sensitive (home.html not Home.html)

### Want a custom domain?
- You can add your own domain (like www.teravoltenergy.com) in Settings → Pages → Custom domain

---

## 🎨 Optional: Custom Domain Setup

1. Buy a domain from:
   - Namecheap
   - GoDaddy
   - Google Domains
2. In GitHub Settings → Pages, add your custom domain
3. In your domain registrar, add DNS records:
   - Type: A
   - Host: @
   - Value: GitHub's IP addresses (shown in GitHub settings)

---

## ✅ Checklist

- [ ] GitHub account created
- [ ] Repository created
- [ ] Files uploaded
- [ ] GitHub Pages enabled
- [ ] Website is live
- [ ] Shared link with others

---

## 🆘 Need Help?

If you run into any issues:
1. Check the GitHub Pages documentation: https://docs.github.com/pages
2. Ask me for help!
3. Check repository Settings → Pages for error messages

---

**Good luck! Your TeraVolt Energy website will be live soon! ⚡**
