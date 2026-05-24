# CI/CD Deployment Guide

This project includes GitHub Actions workflows for automated building and deployment.

## Available Workflows

### 1. Build and Deploy (build-and-deploy.yml)
**Triggers:** Push to `main`, `master`, or `develop` branches; Pull requests to these branches

**What it does:**
- Builds the application on Node.js 18.x and 20.x
- Uploads build artifacts
- Automatically deploys to GitHub Pages on main/master branch push

**GitHub Pages Setup:**
1. Ensure your repository has Pages enabled
2. Go to Settings → Pages → Source and set it to "GitHub Actions"

### 2. Deploy to Vercel (deploy-vercel.yml)
**Triggers:** Push to `main` or `master` branch

**Prerequisites:**
1. Create a Vercel account and project at https://vercel.com
2. Add these secrets to your GitHub repository settings:
   - `VERCEL_TOKEN` - From Vercel account settings
   - `VERCEL_PROJECT_ID` - From your Vercel project settings
   - `VERCEL_ORG_ID` - Your Vercel organization ID

### 3. Deploy to Netlify (deploy-netlify.yml)
**Triggers:** Push to `main` or `master` branch

**Prerequisites:**
1. Create a Netlify account at https://netlify.com
2. Connect your GitHub repository to Netlify
3. Add these secrets to your GitHub repository settings:
   - `NETLIFY_AUTH_TOKEN` - From Netlify user settings
   - `NETLIFY_SITE_ID` - From your Netlify site settings

## Local Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Code Quality

```bash
# Run ESLint
npm run lint

# Fix ESLint issues
npm run lint:fix

# Format code with Prettier
npm run format
```

## GitHub Secrets Setup

To configure deployment platforms, add the required secrets:

1. Go to your GitHub repository
2. Settings → Secrets and variables → Actions
3. Add each required secret for your chosen deployment platform

## Disabling Workflows

If you don't need a specific deployment workflow:
1. Delete the corresponding `.github/workflows/*.yml` file, OR
2. Disable it in GitHub Settings → Actions → Disable a workflow

## Build Matrix

By default, the build workflow tests against:
- Node.js 18.x
- Node.js 20.x

Modify `.github/workflows/build-and-deploy.yml` to change the Node versions tested.
