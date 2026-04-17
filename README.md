# sample_web_app_vue

A sample Vue 3 + Vite single-page application. This repository is the source that the AWS CodePipeline (see [Terraform_FrontEnd_CI_CD](https://github.com/binujacobc/Terraform_FrontEnd_CI_CD)) builds and deploys to the S3 + CloudFront infrastructure provisioned by [Terraform_FrontEnd_Infra](https://github.com/binujacobc/Terraform_FrontEnd_Infra).

## Tech stack

- Vue 3
- Vue Router 4
- Vite 8
- Node.js `^20.19.0 || >=22.12.0`

## Project setup

```sh
npm install
```

### Run in development (hot reload)

```sh
npm run dev
```

### Build for production

```sh
npm run build
```

Built static assets are emitted to `dist/`.

### Preview production build locally

```sh
npm run preview
```

## Project structure

```
.
├── index.html          # Vite entry
├── public/             # Static assets copied as-is
├── src/                # Application source
│   ├── assets/
│   ├── components/
│   ├── router/
│   ├── views/
│   ├── App.vue
│   └── main.js
├── vite.config.js
└── package.json
```

## Deployment

This repo is deployed automatically by AWS CodePipeline. The pipeline is connected to this repository's `main` branch via a CodeStar GitHub connection and runs a CodeBuild project that:

1. Installs dependencies (`npm ci`).
2. Builds the app (`npm run build`).
3. Syncs `dist/` to the S3 hosting bucket.
4. Invalidates the CloudFront distribution.

The `buildspec.yml` consumed by CodeBuild lives in the CI/CD repo. If you prefer to keep the buildspec alongside the source, copy it into the root of this repo and update the CodeBuild project accordingly.

## Related repositories

- **CI/CD pipeline:** https://github.com/binujacobc/Terraform_FrontEnd_CI_CD
- **Hosting infrastructure:** https://github.com/binujacobc/Terraform_FrontEnd_Infra

## IDE recommendation

[VS Code](https://code.visualstudio.com/) + the [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) extension (disable Vetur).
