# Chess-Vibe Cloudflare Pages Deployment Guide

## Option 1: Direct Deployment (Current State)

### Prerequisites
- GitHub account
- Cloudflare account (free tier works)

### Steps

1. **Push to GitHub**
   ```bash
   git push origin claude/refactor-and-publish-011CUrXqqaxrDcf4aNFq2cQX
   ```

2. **Connect to Cloudflare Pages**
   - Go to https://dash.cloudflare.com/
   - Navigate to "Workers & Pages" > "Create application" > "Pages"
   - Click "Connect to Git"
   - Select your repository `mirchaemanuel/chess-vibe`
   - Configure build settings:
     - **Framework preset**: None
     - **Build command**: (leave empty)
     - **Build output directory**: `src`
   - Click "Save and Deploy"

3. **Custom Domain (Optional)**
   - After deployment, go to "Custom domains"
   - Add your domain (e.g., `chess.yourdomain.com`)
   - Follow DNS configuration instructions

### Current Deployment Config

**Build Settings:**
```
Framework: None
Build command: (none)
Build output: src/
Root directory: /
```

**Environment:**
- Node.js version: Not needed
- No environment variables required

---

## Option 2: Modern Build Setup (Recommended)

See MODERNIZATION_PLAN.md for full details on rewriting with:
- Vite build system
- TypeScript
- React/Vue/Svelte
- Testing framework
- Code splitting and optimization

**Modern Build Settings:**
```
Framework: Vite
Build command: npm run build
Build output: dist/
Node.js version: 18
```

---

## Performance Optimization for Cloudflare

1. **Enable HTTP/2 & HTTP/3** (automatic)
2. **Enable Brotli Compression** (automatic)
3. **Use Cache Rules** for static assets:
   - Cache stockfish.* files for 1 year
   - Cache CSS/JS for 1 month
   - Cache HTML for 1 hour

4. **Headers Configuration** (create `_headers` file in src/):
   ```
   /stockfish.*
     Cache-Control: public, max-age=31536000, immutable

   /*.css
     Cache-Control: public, max-age=2592000

   /*.js
     Cache-Control: public, max-age=2592000

   /*.wasm
     Content-Type: application/wasm
     Cache-Control: public, max-age=31536000, immutable
   ```

---

## Monitoring & Analytics

**Cloudflare Web Analytics (Free)**
1. Enable in Cloudflare Dashboard
2. Add analytics snippet to index.html
3. Track page views, performance, and user engagement

**Alternative: Plausible/Umami**
- Privacy-friendly analytics
- Can be self-hosted or use their service

---

## Troubleshooting

**Issue: WASM files not loading**
- Ensure `Content-Type: application/wasm` header is set
- Check CORS settings (should be open for same-origin)

**Issue: Stockfish Web Worker fails**
- Verify `stockfish.js` path is correct
- Check browser console for worker errors
- Ensure CSP headers allow workers

**Issue: 404 on direct URL access**
- Cloudflare Pages handles SPAs automatically
- For deep linking, create `_redirects` file if needed

---

## Cost Estimate

**Cloudflare Pages Free Tier:**
- ✅ Unlimited sites
- ✅ Unlimited requests
- ✅ Unlimited bandwidth
- ✅ 500 builds/month
- ✅ 1 build at a time

**Your project fits 100% within free tier!**

---

## Recommended Next Steps

1. ✅ Deploy current version immediately (works as-is)
2. 📊 Gather user feedback and analytics
3. 🔧 Plan modernization (see MODERNIZATION_PLAN.md)
4. 🚀 Deploy v2 with modern stack
