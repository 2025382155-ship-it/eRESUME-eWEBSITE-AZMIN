Publish this resume website using GitHub Pages (docs folder)

Steps to publish:

1. Create a new GitHub repository (for example: `azmin-resume`).
2. In your local project root (this folder), initialize git, add files, commit, and push:

PowerShell commands:

```powershell
cd "C:\Users\User\Downloads\WEBSITE PROPOSAL"
git init
git add .
git commit -m "Initial site for GitHub Pages"
# Replace <YOUR-REMOTE-URL> with the HTTPS/SSH repo URL from GitHub
git remote add origin <YOUR-REMOTE-URL>
git branch -M main
git push -u origin main
```

3. On GitHub: go to repository Settings → Pages → Source → select `Deploy from a branch` and choose branch `main` and folder `/docs`.
4. Save — GitHub will publish at `https://<your-username>.github.io/<repo-name>/` within a few minutes.

Notes & next improvements:
- Ensure the `picture/`, `audio/`, and `video/` folders are pushed too so images and media load.
- Add a `resume.pdf` to the repo (link it from the pages) so visitors can download a printable copy.
- If you want, I can run the `git` commands here and push (you'll need to provide the remote URL or grant access).
