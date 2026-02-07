# Deployment Guide

Complete guide for deploying the Kalidass Portfolio to production environments.

## Deployment Platforms Overview

| Platform | Cost | Setup Time | Auto Deploy | Custom Domain |
|----------|------|-----------|------------|---|
| Netlify | Free/Paid | 2 mins | Yes (Git) | Yes |
| Vercel | Free/Paid | 2 mins | Yes (Git) | Yes |
| GitHub Pages | Free | 5 mins | Manual | Yes |
| AWS Amplify | Free/Paid | 5 mins | Yes (Git) | Yes |

**Recommended for beginners**: Netlify (free tier is generous, very easy setup)

---

## Netlify Deployment (Recommended)

### Prerequisites
- Netlify account (free at [netlify.com](https://netlify.com))
- GitHub/GitLab/Bitbucket account with your project
- Project built locally: `npm run build`

### Step 1: Push Code to GitHub

```bash
# Initialize git if not done
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial portfolio commit"

# Create repository on GitHub and push
git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
git branch -M main
git push -u origin main
```

### Step 2: Connect to Netlify

1. Go to [app.netlify.com](https://app.netlify.com)
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose Git provider (GitHub, GitLab, or Bitbucket)
4. Authorize Netlify to access your repositories
5. Select your portfolio repository

### Step 3: Configure Build Settings

Fill in the deployment settings:

| Setting | Value |
|---------|-------|
| **Base directory** | (leave empty) |
| **Build command** | `npm run build` |
| **Publish directory** | `dist` |
| **Node version** | 18 |

Click **"Deploy site"**

### Step 4: Automatic Deployments

- Netlify automatically rebuilds and deploys on every push to `main`
- View deployment status: Site → Deploys tab
- Your site is live at: `https://your-site-name.netlify.app`

### Step 5: Custom Domain

To use your own domain (e.g., kalidass.dev):

1. **Purchase domain** from:
   - GoDaddy
   - Namecheap
   - Google Domains
   - Any domain registrar

2. **In Netlify dashboard**:
   - Site settings → Domain management
   - Click **"Add custom domain"**
   - Enter your domain (e.g., `kalidass.dev`)

3. **Update DNS records** at your registrar:
   - Netlify provides DNS records
   - Add them to your domain registrar
   - OR change nameservers to Netlify's

4. **Wait for propagation** (5 mins - 48 hours)

5. **SSL certificate**: Automatic via Let's Encrypt

### Example: Netlify + Custom Domain Setup

```bash
# 1. Push code
git push origin main

# 2. Deploy logs
# Check in Netlify: Site → Deploys

# 3. Set custom domain
# Netlify settings → Domain management → Add domain

# 4. DNS propagation check
# https://whatsmydns.net (search your domain)
```

### Environment Variables (if needed)

In Netlify dashboard:

1. Site settings → **Build & deploy** → **Environment**
2. Click **"Edit variables"**
3. Add your variables:
   ```
   VITE_SUPABASE_URL = your-url
   VITE_SUPABASE_ANON_KEY = your-key
   ```
4. Trigger rebuild: **Deploys** → **Trigger deploy**

---

## Vercel Deployment

### Step 1: Deploy with Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click **"New Project"**
3. Import your GitHub repository
4. Vercel auto-detects Vite configuration
5. Click **"Deploy"**

### Step 2: Automatic Deployments
- Every push to `main` triggers automatic deployment
- Preview URLs for pull requests
- Rollbacks with one click

### Step 3: Custom Domain
1. Project settings → **Domains**
2. Add your custom domain
3. Update DNS or use Vercel nameservers

### Advantages over Netlify
- Faster serverless function execution (if needed)
- Better Edge Network performance
- More scalable for complex applications

---

## GitHub Pages Deployment

### Method 1: Using Vite Base Path

```bash
# Update vite.config.ts
export default defineConfig({
  base: '/portfolio/',
  // ... rest of config
});
```

### Method 2: Deploy Script

```bash
# Build the project
npm run build

# Create gh-pages branch
git checkout --orphan gh-pages
git rm -rf .
cp -r dist/* .
git add .
git commit -m "Deploy to GitHub Pages"
git push origin gh-pages
```

### Method 3: GitHub Actions (Automated)

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run build
      - uses: actions/upload-artifact@v3
        with:
          name: dist
          path: dist
```

### Enable GitHub Pages

1. Repository → **Settings** → **Pages**
2. Source: **GitHub Actions**
3. Your site is live at: `https://username.github.io/portfolio`

---

## AWS Amplify Deployment

### Step 1: Create Amplify App

1. Go to [AWS Amplify Console](https://us-east-1.console.aws.amazon.com/amplify)
2. Click **"New app"** → **"Host web app"**
3. Select GitHub and authorize
4. Choose your repository and branch

### Step 2: Build Settings

Amplify auto-detects:
- **Build command**: `npm run build`
- **Publish directory**: `dist`

Click **"Deploy"**

### Step 3: Custom Domain

1. App settings → **Domain management**
2. Add custom domain
3. Update DNS with provided records

---

## Pre-Deployment Checklist

Before deploying to production:

### Code Quality
- [ ] Run `npm run typecheck` - no errors
- [ ] Run `npm run lint` - no errors
- [ ] Run `npm run build` - completes successfully
- [ ] Run `npm run preview` - looks good

### Content
- [ ] Update name/bio with correct info
- [ ] Verify all links are correct
- [ ] Check social media links are valid
- [ ] Resume PDF is up to date
- [ ] All project descriptions are accurate

### Assets
- [ ] Logo looks good in navigation
- [ ] Logo appears in browser tab
- [ ] Resume PDF downloads correctly
- [ ] Images are optimized

### Performance
- [ ] Check bundle size: `npm run build`
- [ ] All animations are smooth (at 60fps)
- [ ] No console errors in preview

### Security
- [ ] No secrets in environment variables
- [ ] No API keys in source code
- [ ] No passwords or tokens in files
- [ ] `.gitignore` is properly configured

### Responsiveness
- [ ] Test on mobile browsers
- [ ] Test on tablet
- [ ] Test on desktop
- [ ] Test menu on mobile

### Links & Navigation
- [ ] All navigation links work
- [ ] Social media links open correctly
- [ ] Resume download works
- [ ] No 404 errors

---

## Post-Deployment Tasks

### After Going Live

1. **Test live site**
   - Visit your deployed URL
   - Test all navigation
   - Check all links work
   - Test on mobile

2. **Monitor performance**
   ```bash
   # Use Lighthouse in Chrome DevTools (F12)
   # Check Performance, Accessibility, SEO
   ```

3. **Set up analytics** (optional)
   - Google Analytics
   - Vercel Analytics
   - Netlify Analytics

4. **Backup configuration**
   ```bash
   # Keep deployment settings documented
   # Save environment variables securely
   ```

5. **Create deployment log**
   ```
   Portfolio Deployed: 2026-02-07
   Platform: Netlify
   Domain: kalidass.dev
   Build Time: ~30 seconds
   ```

---

## Continuous Deployment Workflow

### Typical Update Workflow

```bash
# 1. Make changes locally
# Edit App.tsx or other files

# 2. Test locally
npm run dev
# Check changes in http://localhost:5173

# 3. Build and preview
npm run build
npm run preview

# 4. Commit and push
git add .
git commit -m "Update portfolio with new project"
git push origin main

# 5. Monitor deployment
# Check Netlify/Vercel dashboard
# Deployment completes automatically

# 6. Verify live site
# Visit your deployed URL
```

### Rollback if Issues Occur

**On Netlify:**
1. Deploys tab
2. Find previous successful deploy
3. Click **"Publish deploy"**

**On Vercel:**
1. Deployments → Find previous deploy
2. Click **"..." → "Promote to Production"**

---

## Custom Domain DNS Setup

### Netlify DNS
Netlify provides nameservers:
```
dns1.p09.nsone.net
dns2.p09.nsone.net
dns3.p09.nsone.net
dns4.p09.nsone.net
```

Update at your registrar (GoDaddy, Namecheap, etc.)

### Manual DNS Records
If not using Netlify nameservers, add these records at your registrar:

```
Type: A
Name: @
Value: 75.2.60.5

Type: CNAME
Name: www
Value: your-site.netlify.app
```

### DNS Verification
Check DNS propagation: [whatsmydns.net](https://whatsmydns.net)

---

## Troubleshooting Deployments

### Issue: Build Fails on Deployment

**Error**: `npm: not found`
- Solution: Update Node version in build settings
- Netlify: Build settings → Environment → NODE_VERSION = 18

**Error**: `dist folder not found`
- Solution: Check `npm run build` works locally
- Verify package.json has all dependencies
- Check publish directory is set to `dist`

### Issue: Site Shows Blank Page

**Solution**: Add redirect rule in `netlify.toml`:
```toml
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Issue: Styles Not Loading

- Clear browser cache: `Ctrl+Shift+Delete`
- Hard refresh: `Ctrl+Shift+R`
- Check CSS files exist in dist/
- Verify Tailwind CSS build completed

### Issue: Environment Variables Not Working

- Rebuild site after adding variables
- Check variable names start with `VITE_`
- Verify names match in code
- Restart dev server after local `.env` changes

### Issue: Custom Domain Not Working

- Wait 24-48 hours for DNS propagation
- Verify DNS records at registrar
- Use DNS checker: [whatsmydns.net](https://whatsmydns.net)
- Check Netlify domain settings

---

## Performance Optimization

### Measure Performance
```bash
# Netlify/Vercel provide built-in analytics
# Also use Chrome Lighthouse: F12 → Lighthouse

# Run locally:
npm run build
npm run preview
# Open in Chrome → F12 → Lighthouse → Analyze page load
```

### Key Metrics
- **Largest Contentful Paint (LCP)**: < 2.5s (good)
- **First Input Delay (FID)**: < 100ms (good)
- **Cumulative Layout Shift (CLS)**: < 0.1 (good)

### Optimization Tips
- Images: Use WebP format, optimize size
- Code: Tree-shaking enabled in Vite build
- Caching: Netlify/Vercel handle automatically
- Minification: Automatic in production build

---

## Security Best Practices

### Before Deploying
```bash
# 1. Never commit secrets
grep -r "password" src/
grep -r "API_KEY" src/
# Should return nothing

# 2. Check .gitignore
cat .gitignore
# Should include: node_modules/, .env.local, .git

# 3. Review environment variables
cat .env
# Only public keys (VITE_* are safe)
```

### After Deploying
- Monitor for suspicious activity
- Keep Node/npm updated
- Update dependencies regularly: `npm update`
- Use dependabot for automatic dependency updates

---

## Quick Reference: Deploy Commands

```bash
# Netlify CLI
npm install -g netlify-cli
netlify deploy --prod --dir=dist

# Build anywhere
npm run build
npm run preview

# Git workflow
git add .
git commit -m "message"
git push origin main
```

---

## Getting Help

### Deployment Platform Docs
- Netlify: https://docs.netlify.com/
- Vercel: https://vercel.com/docs
- GitHub Pages: https://pages.github.com/
- AWS Amplify: https://docs.amplify.aws/

### Common Resources
- Troubleshooting: Platform dashboard → Logs
- Performance: Chrome Lighthouse
- DNS Issues: whatsmydns.net

---

**Congratulations on deploying your portfolio!** Once live, monitor performance and keep content updated regularly.
