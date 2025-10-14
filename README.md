# BLTN News - Legal Pages

This directory contains the legal pages for BLTN News mobile app, hosted via GitHub Pages.

## Contents

- **index.html** - Landing page with links to all legal documents
- **privacy.html** - Privacy Policy
- **terms.html** - Terms of Service

## Deployment to GitHub Pages

### Option 1: Via GitHub Website (Easiest)

1. **Push to GitHub:**
   ```bash
   cd /Users/kunalaswani/BLTNApp
   git add docs/
   git commit -m "Add legal pages for GitHub Pages"
   git push origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your GitHub repository
   - Click **Settings** → **Pages**
   - Under "Source", select **main** branch and **/docs** folder
   - Click **Save**
   - Wait 1-2 minutes for deployment

3. **Your pages will be live at:**
   - `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`
   - `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/privacy.html`
   - `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/terms.html`

### Option 2: Using Custom Domain (Optional)

If you own a domain like `bltn.news`:

1. Create a `CNAME` file in this directory with your domain:
   ```
   bltn.news
   ```

2. Add DNS records at your domain provider:
   - Type: `A` Record
   - Host: `@`
   - Points to: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`

3. Pages will be accessible at:
   - `https://bltn.news/`
   - `https://bltn.news/privacy.html`
   - `https://bltn.news/terms.html`

## After Deployment

Update these URLs in your mobile app:

1. Open `mobile/lib/src/config/constants.dart`
2. Update:
   ```dart
   static const String privacyPolicyUrl = 'https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/privacy.html';
   static const String termsOfServiceUrl = 'https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/terms.html';
   ```

## Testing Locally

To preview locally:

```bash
cd /Users/kunalaswani/BLTNApp/docs
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Maintenance

These pages should be reviewed and updated when:
- You add new features that collect data
- You change third-party services
- Laws or regulations change
- You modify subscription terms

---

**Last Updated:** October 14, 2025
