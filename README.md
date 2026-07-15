# Afifa Yaseen — Portfolio

A static HTML/CSS portfolio site (no build tools required) showcasing cybersecurity and digital forensics work.

## Before you deploy — fill these in

1. **Your headshot** — replace the placeholder frame in `index.html` (`<div class="frame">`) with an `<img>` tag pointing to a photo in `assets/`, e.g.:
   ```html
   <img src="assets/headshot.jpg" alt="Afifa Yaseen" style="width:100%; display:block;" />
   ```
2. **Contact info** — in `contact.html`, replace:
   - `your.email@example.com` with your real email
   - The LinkedIn placeholder with your profile URL
   - The Formspree form action URL (see below)
3. **Bio details** — in `about.html`, add your university name and graduation year in the timeline.
4. **Project descriptions** — in `projects.html`, the `ForenSIDS` description is a placeholder — update it to match what that repo actually does.

## Making the contact form actually send you email

The form currently points to a placeholder Formspree endpoint. To make it work:
1. Go to https://formspree.io and sign up free.
2. Create a new form, copy the endpoint it gives you (looks like `https://formspree.io/f/abc123xy`).
3. Paste it into the `action="..."` attribute of the `<form>` tag in `contact.html`.

## Deploying to GitHub

```bash
cd portfolio
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/afifahyaseen/portfolio.git
git push -u origin main
```

(Create the empty `portfolio` repo on GitHub first at https://github.com/new — don't initialize it with a README, since you already have one.)

## Deploying to Vercel

**Option A — via the Vercel website (easiest):**
1. Go to https://vercel.com and sign in with your GitHub account.
2. Click **Add New → Project**.
3. Select your `portfolio` repository.
4. Framework preset: choose **Other** (this is a plain static site — no build step needed).
5. Click **Deploy**. Vercel will give you a live URL like `afifa-portfolio.vercel.app` within a minute.

**Option B — via the command line:**
```bash
npm install -g vercel
cd portfolio
vercel login
vercel --prod
```

Either way, every time you push a new commit to `main` on GitHub, Vercel will automatically redeploy the site.

## File structure

```
portfolio/
├── index.html      # Home
├── about.html       # About / background
├── skills.html      # Skills & tools
├── projects.html    # Project case files
├── contact.html      # Contact form + info
├── styles.css        # Shared design system
└── assets/           # Put your headshot / images here
```
