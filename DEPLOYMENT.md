# Deployment Guide - GitHub Pages

## 🚀 Quick Deploy to GitHub Pages

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** icon in the top right → **New repository**
3. Name it: `uae-school-network-map` (or your preferred name)
4. Set to **Public** (required for free GitHub Pages)
5. Click **Create repository**

### Step 2: Upload Files

**Option A: Using GitHub Web Interface**
1. In your new repository, click **uploading an existing file**
2. Drag and drop all files from the "Final Map" folder:
   - `index.html`
   - `all_schools.json`
   - `README.md`
3. Add commit message: "Initial commit - UAE School Network Map"
4. Click **Commit changes**

**Option B: Using Git Command Line**
```bash
cd "Final Map"
git init
git add .
git commit -m "Initial commit - UAE School Network Map"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/uae-school-network-map.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. In your repository, click **Settings**
2. Scroll down to **Pages** (in the left sidebar)
3. Under **Source**, select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**
5. Wait 1-2 minutes for deployment

### Step 4: Access Your Map

Your map will be available at:
```
https://YOUR_USERNAME.github.io/uae-school-network-map/
```

Example: `https://johndoe.github.io/uae-school-network-map/`

---

## 🔧 Alternative Hosting Options

### Netlify (Drag & Drop)
1. Go to [Netlify](https://www.netlify.com/)
2. Sign up (free)
3. Drag the "Final Map" folder onto the deploy zone
4. Get instant URL: `https://random-name.netlify.app`

### Vercel
1. Go to [Vercel](https://vercel.com/)
2. Sign up with GitHub
3. Import your repository
4. Auto-deploys on every commit

### GitHub Codespaces (Preview)
1. In your repository, click **Code** → **Codespaces**
2. Create a codespace
3. Run: `python -m http.server 8000`
4. Click the forwarded port to preview

---

## 📱 Sharing Your Map

Once deployed, you can share:
- **Direct Link**: Send the GitHub Pages URL
- **QR Code**: Generate a QR code pointing to your URL
- **Embed**: Use an iframe to embed in other websites
- **Social Media**: Share with preview image

---

## 🔄 Updating the Map

### To Update Data:
1. Edit `all_schools.json` locally
2. Commit and push changes
3. GitHub Pages auto-updates in 1-2 minutes

### To Update Design:
1. Edit `index.html` locally
2. Test locally: `python -m http.server 8000`
3. Commit and push when ready

---

## ⚙️ Custom Domain (Optional)

### Add Your Own Domain:
1. Buy a domain (e.g., from Namecheap, GoDaddy)
2. In GitHub repository **Settings** → **Pages**
3. Enter your custom domain
4. Update DNS records at your domain provider:
   ```
   Type: CNAME
   Name: www
   Value: YOUR_USERNAME.github.io
   ```

---

## 🐛 Troubleshooting

### Map Not Loading?
- Check browser console (F12) for errors
- Verify `all_schools.json` is in same folder as `index.html`
- Ensure files are committed to `main` branch

### 404 Error?
- Wait 2-3 minutes after enabling Pages
- Check Settings → Pages shows green checkmark
- Verify branch and folder are correct

### Schools Not Appearing?
- Check `all_schools.json` is valid JSON
- Open browser console to see loading errors
- Verify file path is correct (case-sensitive on Linux)

---

## 📊 Analytics (Optional)

### Add Google Analytics:
Add before `</head>` in `index.html`:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

---

## ✅ Deployment Checklist

- [ ] Repository created on GitHub
- [ ] All files uploaded (`index.html`, `all_schools.json`, `README.md`)
- [ ] GitHub Pages enabled in Settings
- [ ] Map loads at GitHub Pages URL
- [ ] All 122 schools visible on map
- [ ] Toggle buttons work
- [ ] Popups display correctly
- [ ] Mobile responsive (test on phone)
- [ ] README displays on repository home page

---

**Your map is now live and accessible to anyone with the link!** 🎉
