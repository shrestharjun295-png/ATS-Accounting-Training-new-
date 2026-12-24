# ATS Academy — Accounting Training Portal

A responsive React + Vite demo for ATS Accounting Training.

## Important demo limitation
This first version stores a demo student's name and test history in the current browser using `localStorage`. It does **not** yet provide real student accounts, shared multi-device data, secure admin access, or cloud backups. Do not use it for real student records until Supabase authentication, database tables, and Row Level Security policies are configured.

## Run locally

1. Install Node.js (LTS) from https://nodejs.org/
2. Open this folder in VS Code.
3. Open Terminal and run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite.

## Publish on GitHub Pages

1. Create a GitHub repository named `ats-accounting-training`.
2. Upload/commit all files in this project to the repository's `main` branch.
3. Open **Settings → Pages** and set Source to **GitHub Actions**.
4. The workflow in `.github/workflows/deploy.yml` builds and deploys the site.
5. The expected URL is `https://YOUR-USERNAME.github.io/ats-accounting-training/`.

If you use a different repository name, change `base` in `vite.config.js` to `'/YOUR-REPOSITORY-NAME/'`.

## Next production steps
- Connect Supabase Auth for student and admin sign-in.
- Add profiles, question bank, attempts, answers, and progress tables.
- Enable Row Level Security on every exposed table.
- Keep the Supabase service-role/secret key off the frontend. Only use the publishable key in browser code.
- Move scoring and level assignment to a trusted server-side function before using this for formal exams.
