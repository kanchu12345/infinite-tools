# tools.infiniteweb.dev

Standalone Free AI, PDF & Tax Calculators hub (15 HTML pages + sitemap.xml).

## Deploy to GitHub Pages

1. Create a **Public** empty repository on GitHub: `https://github.com/new` → name: `infinite-tools`
2. Open PowerShell inside this folder and run:

```powershell
git init
git add .
git commit -m "Initial deploy for tools.infiniteweb.dev"
git branch -M main
git remote add origin https://github.com/kanchu12345/infinite-tools.git
git push -u origin main
```

3. Go to GitHub repo → **Settings** → **Pages**:
   - **Source:** Deploy from a branch → `main` / `/ (root)` → **Save**
   - **Custom domain:** `tools.infiniteweb.dev` → **Save**
   - Wait for DNS check, then enable **Enforce HTTPS** ✅

4. Submit `https://tools.infiniteweb.dev/sitemap.xml` in Google Search Console.
