# The Clinic@Southbank website

Source for [www.southbankclinic.co.uk](https://www.southbankclinic.co.uk), built with Vite, React, TypeScript, Tailwind CSS and shadcn/ui.

## Local development

Requires Node.js 20.19+ or 22.12+ (the deploy workflow uses the latest LTS).

```sh
npm ci
npm run dev        # http://localhost:8080
```

Before opening a pull request:

```sh
npm run lint
npm run typecheck
npm run build
```

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes `dist/` to GitHub Pages under the custom domain in `CNAME`. Pull requests run the same install, lint, typecheck and build steps without deploying.

## UI components

Only the shadcn/ui components the site uses are kept in `src/components/ui`. Add more with `npx shadcn@latest add <component>`.
