# Employee Loan Calculator (static site)

Files: index.html (the app), xlsx.full.min.js (SheetJS, bundled so no CDN is needed), render.yaml (optional).

## Deploy on Render
1. Push this folder to a GitHub/GitLab repo.
2. Render dashboard > New > Static Site > pick the repo.
3. Build Command: leave empty. Publish Directory: `.`
4. Deploy. (Or use New > Blueprint, which reads render.yaml.)

Employee data stays in each user's own browser (localStorage); nothing is sent to a server.
