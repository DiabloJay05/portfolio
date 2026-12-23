# Personal Portfolio Website — diablojay.co.za

Source files for Joshua Wilson's portfolio website.

## Files
- `index.html`: Responsive single-page portfolio (Tailwind CSS, dark mode).
- `CNAME`: Domain configuration (`diablojay.co.za`) for GitHub Pages.
- `preview.png`: Rendered visual preview of the layout.

## Deployment Instructions

### 1. Create a Repository on GitHub
Create a new public repository under your GitHub account (`DiabloJay05`):
- Recommended name: `portfolio` or `diablojay.github.io`

### 2. Push these files to GitHub
From this directory in a terminal / PowerShell:
```bash
git init -b main
git add index.html CNAME preview.png README.md
git commit -m "feat: initial portfolio release for diablojay.co.za"
git remote add origin https://github.com/DiabloJay05/<REPO_NAME>.git
git push -u origin main
```

### 3. Enable GitHub Pages
1. Go to repository **Settings** → **Pages**.
2. Under **Build and deployment**:
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)`
3. Under **Custom domain**:
   - Verify `diablojay.co.za` is populated (from the `CNAME` file).
   - Check **Enforce HTTPS** once DNS resolves.

### 4. DNS Configuration for `diablojay.co.za`
Configure these records at your domain registrar/DNS provider:

- **Apex Domain (`@`):** 4 `A` Records:
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`

- **Subdomain (`www`):** 1 `CNAME` Record:
  - Host: `www`
  - Value: `DiabloJay05.github.io`
