# GitHub Pages Deployment Guide for BLTN News Legal Pages

Follow these steps to host your Privacy Policy and Terms of Service on GitHub Pages (FREE).

---

## Step 1: Create GitHub Repository

1. Go to https://github.com and sign in (or create an account)
2. Click the **+** icon (top right) → **New repository**
3. Set repository name: `bltn-news` (or any name you prefer)
4. Choose **Public** (required for free GitHub Pages)
5. Click **Create repository**

---

## Step 2: Initialize Git and Push Your Code

Open Terminal and run these commands:

```bash
# Navigate to your project
cd /Users/kunalaswani/BLTNApp

# Initialize git repository
git init

# Add all files
git add .

# Create first commit
git commit -m "Initial commit with legal pages"

# Add your GitHub repository as remote
# Replace YOUR-USERNAME and YOUR-REPO-NAME with your actual values
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# Push to GitHub
git branch -M main
git push -u origin main
```

**Example:**
If your GitHub username is `kunalaswani` and repo is `bltn-news`:
```bash
git remote add origin https://github.com/kunalaswani/bltn-news.git
```

---

## Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Click **Pages** (left sidebar)
4. Under "Source":
   - Branch: Select **main**
   - Folder: Select **/docs**
5. Click **Save**

**Wait 1-2 minutes** for GitHub to deploy your pages.

---

## Step 4: Get Your URLs

Your pages will be accessible at:

```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/privacy.html
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/terms.html
```

**Example for username `kunalaswani` and repo `bltn-news`:**
```
https://kunalaswani.github.io/bltn-news/
https://kunalaswani.github.io/bltn-news/privacy.html
https://kunalaswani.github.io/bltn-news/terms.html
```

---

## Step 5: Update Your Flutter App

1. Open `mobile/lib/src/config/constants.dart`

2. Replace the placeholder URLs:

```dart
// Before:
static const String privacyPolicyUrl = 'https://bltn.news/privacy';
static const String termsOfServiceUrl = 'https://bltn.news/terms';

// After (replace with YOUR actual URLs):
static const String privacyPolicyUrl = 'https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/privacy.html';
static const String termsOfServiceUrl = 'https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/terms.html';
```

3. Test the links in your app to make sure they open correctly!

---

## Step 6: Verify Deployment

1. Open your GitHub Pages URL in a browser
2. Click on "Privacy Policy" and "Terms of Service"
3. Verify the pages load correctly
4. Test the links in your mobile app (Settings → Privacy Policy)

---

## Troubleshooting

### Pages not loading (404 error)?
- Wait 2-5 minutes for GitHub Pages to deploy
- Check that you selected **/docs** folder (not root)
- Verify your repository is **Public**

### Wrong URL?
- Go to GitHub repo → Settings → Pages
- Copy the URL shown at the top ("Your site is published at...")
- Use that exact URL (with `/privacy.html` or `/terms.html` appended)

### Need to make changes?
1. Edit the HTML files in `/Users/kunalaswani/BLTNApp/docs/`
2. Commit and push changes:
   ```bash
   git add docs/
   git commit -m "Update legal pages"
   git push
   ```
3. Changes will be live in 1-2 minutes

---

## Optional: Custom Domain

If you buy a domain like `bltn.news`:

1. Create file `docs/CNAME` with content:
   ```
   bltn.news
   ```

2. Add DNS records at your domain provider:
   - Type: **A** records pointing to:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`

3. Your pages will be at:
   - `https://bltn.news/privacy.html`
   - `https://bltn.news/terms.html`

---

## Complete! 🎉

Your legal pages are now:
- ✅ Hosted for FREE
- ✅ HTTPS secure
- ✅ Accessible worldwide
- ✅ Ready for App Store/Play Store submission

**Remember to update your app's constants.dart with the final URLs!**
