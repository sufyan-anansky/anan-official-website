# Anan Sustainability Establishment for Communications and Information Technology

A bilingual, Arabic-first single-page website for Anan Sustainability Establishment for Communications and Information Technology.

## Requirements

- Node.js 20.9 or newer
- npm

## Local development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The root route redirects to
Arabic (`/ar`); English is available at `/en`.

## Validation

```bash
npm run lint
npx tsc --noEmit
npm run build
```

## CI/CD on Hostinger

GitHub Actions runs lint, TypeScript checking, and a production build for pull
requests into `main` or `production`, and for pushes to either branch. Hostinger
deploys the `production` branch from the connected GitHub repository.

To connect or verify the production deployment in Hostinger hPanel:

1. Open **Websites → anansky.sa → Dashboard** and choose **Connect Git
   provider** (or **Deploy from Git** from the menu if the app was uploaded).
2. Authorize GitHub and select `sufyan-anansky/anan-official-website`, branch
   `production`, and the repository root.
3. Confirm auto-deployment is on. Hostinger should detect Next.js; use Node.js
   22, `npm ci` for install, `npm run build` for build, and `npm start` to run.
4. Set the SMTP and contact form variables from `.env.example` in the app's
   Hostinger environment settings. Keep their values in Hostinger, not GitHub.

After the initial connection, pushes to `production` trigger Hostinger's
deployment. Use GitHub branch protection to require the **CI / Lint, typecheck,
and build** check before merging pull requests into `production`.

`DESIGN.md` is the visual source of truth. Its tokens are mirrored in
`src/app/globals.css` and mapped to utility classes in `tailwind.config.ts`.
