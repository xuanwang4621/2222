# MESIF Animation (Static)

This folder is GitHub Pages ready.

## Publish to GitHub Pages (manual, simplest)

1. Create a new GitHub repository (public), e.g. `mesif-animation`.
2. Push this folder content to the repository root.

### Commands (PowerShell)

```powershell
cd e:\Wang_Xuan\Cacbe\mesif-gh-pages

git init
git add -A
git commit -m "Publish static MESIF animation"

git branch -M main
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/<REPO_NAME>.git
git push -u origin main
```

3. In GitHub: **Settings → Pages**
   - **Build and deployment**: Deploy from a branch
   - **Branch**: `main` / `(root)`

4. Wait ~1–3 minutes, then open:

`https://<YOUR_GITHUB_USERNAME>.github.io/<REPO_NAME>/`

## Local preview

```powershell
cd e:\Wang_Xuan\Cacbe\mesif-gh-pages
python -m http.server 8000
```

Then open `http://localhost:8000/`.
