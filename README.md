# Najaf Ali – portfolio

Static site for Cloudflare Pages. No build step.

- `index.html` – the whole site (role tabs: `#frontend`, `#backend`, `#full-stack`, `#ai-native`, `#project-manager`)
- `resumes/` – the five tailored PDF resumes linked from the role tabs
- `_headers` – security headers (HSTS, CSP, X-Frame-Options, Permissions-Policy) applied by Cloudflare Pages

## Deploy

**Option A – from GitHub (auto-deploys on every push)**
1. Push this folder to a GitHub repo, e.g. `Najaf-Mirrani/portfolio`.
2. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → pick the repo.
3. Framework preset: None. Build command: empty. Build output directory: `/`.

**Option B – direct upload**
Cloudflare dashboard → Workers & Pages → Create → Pages → Upload assets → drop this folder.

To update a resume, replace the PDF in `resumes/` with the same file name and redeploy.
