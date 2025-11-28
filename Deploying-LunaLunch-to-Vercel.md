# Deploying LunaLunch to Vercel

This guide explains how to deploy the LunaLunch React + Vite prototype to Vercel using either:

1. The **Vercel website (GitHub integration)**  
2. The **Vercel CLI from a VS Code terminal**

---

## Prerequisites

- A GitHub repository containing the LunaLunch code
- A Vercel account: https://vercel.com
- Node.js and npm installed locally (for CLI deployment)

LunaLunch is a **Vite + React** app. Build/output details:

- Build command: `npm run build`
- Output directory: `dist`

---

## Option 1 — Deploy via Vercel Website (GitHub Integration)

This is the simplest method once the repo is on GitHub.

### 1. Connect GitHub repo

1. Go to **https://vercel.com/dashboard** and log in.
2. Click **“Add New…” → Project”**.
3. Under **Import Git Repository**, click **“Continue with GitHub”**.
4. Authorize GitHub if prompted.
5. Find and select the `luna-lunch` repository.
6. Click **Import**.

### 2. Configure project settings

When Vercel asks for project settings:

- **Framework Preset:** `Vite`
- **Build Command:** `npm run build`  (default for Vite)
- **Output Directory:** `dist`        (default for Vite)
- **Install Command:** `npm install`  (default; leave as-is)

You generally do not need any environment variables for this prototype.

Click **Deploy**.

### 3. Wait for deployment

Vercel will:

- Install dependencies
- Run `npm run build`
- Upload the `dist` directory

Once complete, you’ll get a live URL like:

`https://lunalunch.vercel.app` (the exact subdomain may differ).

You can rename the project / domain from the Vercel dashboard under **Settings → Domains**.

---

## Option 2 — Deploy from VS Code using Vercel CLI

Use this if you want to deploy directly from your local machine.

### 1. Install dependencies and test locally

From the project root (where `package.json` lives):

```bash
npm install
npm run dev
```

Visit the local URL:

```
http://localhost:5173
```
If everything looks correct, stop the dev server:
- Press `Ctrl + C` in the terminal.

### 2. Install the Vercel CLI

If you haven't installed it yet:

```bash
npm install -g vercel
```

### 3. Log in to Vercel

```bash
vercel login
```

Follow the instructions in your terminal (email linnk or GitHub authentication).

### 4. First-time Deployment (Preview)
From the project root folder (where `package.json` is located):

```bash
vercel
```

You will be prompted:

**Link to existing project?**
- If this is the first deployment: choose `No` --> `Create a new project`

**Project name:**
- Accept the default or type: `lunalunch`

**Framewprk preset:**
- Choose `Vite` if prompted

**Build command / Output directory**
- Build: `npm run build`
- Output: `dist`

After deployment you will receive a preview URL such as:

```
https://lunalunch-xyz.vercel.app
```

### 5. Production Deployment
Once you're satisfied with the preview deployment:

```bash
vercel --prod
```

This creates (or updates) your production deployment, which becomes your main public URL.

## Updating the Deployment

**If using GitHub integration:
- Push any changes to the connected branch (usually `main`)
- Vercel automatically rebuilds and redeploys

**If using the Vercel CLI:
- Pull the latest code
- Run the production deployment command again:

```bash
vercel --prod
```

## Troubleshooting

**Build fails with "Command npm run build existed with 1"
- Ensure dependencies are installed:
```bash
npm install
```

- Try building local:
```bash
npm run build
```

- Fix any errors shown before deploying again.

**Blank page or 404 after deployment
Verify:
- **Framework:** `Vite`
- **Output directory:** `dist`
- Build completed successfully

If problems persist, open the Vercel dashboard and review deployment logs:

**Vercel Dashboard --> Project --> Deployments --> View Logs**