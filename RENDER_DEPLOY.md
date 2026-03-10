# Deploy to Render.com - Full Tutorial

## Overview
This guide will walk you through deploying the Waukee Resources unblocked games platform to Render.com with a **working Ultraviolet proxy**.

**What you'll get:**
- Free HTTPS URL (like `https://waukee-resources.onrender.com`)
- Working proxy for browsing any website
- All 20 games playable
- Database & analytics working
- Auto-deploy on git push

---

## Prerequisites

1. **GitHub account** (free) - https://github.com
2. **Render account** (free) - https://render.com

---

## Step 1: Upload to GitHub

### Option A: Using GitHub Website (Easiest)

1. Go to https://github.com/new
2. Repository name: `waukee-resources`
3. Make it **Public** or **Private**
4. Click **Create repository**
5. Scroll down to "...or upload an existing file"
6. Click **uploading an existing file**
7. Drag and drop ALL files from your `waukee-resources` folder:
   ```
   server.js
   db.js
   uv.config.js
   setup-games.js
   package.json
   package-lock.json
   render.yaml
   .gitignore
   README.md
   RENDER_DEPLOY.md
   public/ (entire folder)
   ```
8. Click **Commit changes**

### Option B: Using Git Command Line

```bash
# Navigate to project folder
cd /path/to/waukee-resources

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit"

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/waukee-resources.git

# Push
git push -u origin main
```

---

## Step 2: Deploy to Render

1. Go to https://dashboard.render.com
2. Click **New +** → **Web Service**
3. Connect your **GitHub** account
4. Find and select your `waukee-resources` repository
5. Click **Connect**

### Configure the Service:

| Setting | Value |
|---------|-------|
| **Name** | waukee-resources (or any name) |
| **Environment** | Node |
| **Region** | Choose closest to you |
| **Branch** | main |
| **Build Command** | `npm install` |
| **Start Command** | `npm start` |
| **Plan** | Free |

6. Click **Advanced** and add Environment Variable:
   - **Key:** `PORT`
   - **Value:** `10000`

7. Click **Create Web Service**

---

## Step 3: Wait for Deployment

Render will:
1. Clone your repo
2. Run `npm install`
3. Start the server
4. Give you a URL like:
   ```
   https://waukee-resources.onrender.com
   ```

**This takes 2-5 minutes.**

You'll see logs like:
```
==> Running build command 'npm install'
...
==> Running 'npm start'
✅ Waukee Resources running at http://localhost:10000
```

---

## Step 4: Test Your Site

1. Open the Render URL on your iOS device
2. You should see the calculator
3. Enter code: **6741**
4. Click **Proxy** tab
5. Type `google.com`
6. If Google loads → **SUCCESS!** ✅

---

## Step 5: Custom Domain (Optional)

1. In Render dashboard, click your service
2. Go to **Settings** → **Custom Domain**
3. Add your domain (e.g., `games.yourdomain.com`)
4. Follow DNS instructions

---

## Troubleshooting

### Build Fails

**Problem:** `npm install` fails

**Solution:**
1. Check `package.json` is in repo root
2. Ensure `package-lock.json` is committed
3. Try clearing build cache in Render dashboard

### Proxy Doesn't Work

**Problem:** Proxy shows blank screen

**Solution:**
1. Check server.js has these headers at the TOP:
```javascript
app.use((req, res, next) => {
  res.removeHeader("X-Frame-Options");
  res.removeHeader("Content-Security-Policy");
  res.setHeader("Cross-Origin-Embedder-Policy", "unsafe-none");
  res.setHeader("Cross-Origin-Opener-Policy", "unsafe-none");
  res.setHeader("Cross-Origin-Resource-Policy", "cross-origin");
  next();
});
```

2. Redeploy

### Site Says "Not Found"

**Problem:** 404 errors

**Solution:**
1. Check `public/` folder is in repo
2. Verify `server.js` has:
```javascript
app.use(express.static(path.join(__dirname, "public")));
```

### Games Don't Load

**Problem:** Game folders missing

**Solution:**
1. Ensure `public/games/` folder with all 20 subfolders is committed
2. Each game needs `index.html` inside its folder

---

## Free Tier Limits

| Feature | Limit |
|---------|-------|
| **Uptime** | Spins down after 15 min idle |
| **Cold start** | ~30 seconds to wake up |
| **Bandwidth** | 100 GB/month |
| **Build time** | 500 min/month |

**Tips:**
- First visit may be slow (cold start)
- After that, it's fast while active
- Use a ping service to keep it awake (optional)

---

## Updating Your Site

When you make changes:

```bash
git add .
git commit -m "Updated something"
git push
```

Render **auto-deploys** on every push!

---

## iOS-Specific Setup

### Add to Home Screen

1. Open your Render URL in Safari
2. Tap **Share** button (square with arrow)
3. Scroll down, tap **"Add to Home Screen"**
4. Name it (e.g., "Games")
5. Tap **Add**

Now it looks like a real app! 📱

### Full Screen Mode

1. Open from Home Screen icon
2. No Safari UI - just the game!
3. Swipe up from bottom to exit

---

## Security Notes

- Your site is public (anyone with URL can access)
- Use a private repo if you want
- Consider adding a different unlock code in `calculator.js`
- Change line 12: `const UNLOCK_CODE = '6741';`

---

## Quick Reference

| What | Where |
|------|-------|
| **GitHub Repo** | https://github.com/YOUR_USERNAME/waukee-resources |
| **Render Dashboard** | https://dashboard.render.com |
| **Your Site** | https://waukee-resources.onrender.com |
| **Unlock Code** | 6741 |
| **Games Count** | 20 |

---

## Need Help?

- Render Docs: https://render.com/docs
- Common Issues: https://render.com/docs/troubleshooting
- Discord: https://render.com/discord

---

**You're done! Enjoy your unblocked games site! 🎮**
