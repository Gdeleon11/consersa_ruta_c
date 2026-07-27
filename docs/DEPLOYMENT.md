# Deployment Guide — Vercel & GitHub

## Repository Configuration
- **Repository:** `https://github.com/Gdeleon11/consersa_ruta_c.git`
- **Main Branch:** `main`
- **Development Branch:** `build/ruta-c`

## Steps to Deploy on Vercel

1. **GitHub Sync:**
   ```bash
   git checkout main
   git merge build/ruta-c
   git push origin main
   ```

2. **Vercel Project Setup:**
   - Import repository `Gdeleon11/consersa_ruta_c` in Vercel.
   - Framework Preset: `Astro`
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Node.js Version: `18.x` or `20.x`

3. **Verification Checklist:**
   - HTTPS enabled automatically.
   - Asset loading (video & images) verified without 404s.
   - External link `https://www.consersa-gua.com/` working in new tab.
   - Contact form interactive in demo mode.
   - Clean 404 fallback routing.
