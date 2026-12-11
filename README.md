# Sachin Ragav — Personal Portfolio

A lightweight, responsive static portfolio. This version intentionally uses **plain HTML, CSS and JavaScript** instead of React or icon-library imports, avoiding the `lucide-react` export error that caused the earlier white screen.

## Run locally
You do not need `npm install` or a build step.

**Option 1 — VS Code**
- Open this folder in VS Code.
- Install the Live Server extension if you do not already have it.
- Right-click `index.html` → **Open with Live Server**.

**Option 2 — Python**
From this folder, run:
```bash
python -m http.server 5500
```
Then open `http://localhost:5500`.

## Deploy free with Vercel
1. Create a new public or private GitHub repository, for example `sachin-ragav-portfolio`.
2. Upload the contents of this folder (make sure `index.html` is at the repository root).
3. Sign in at https://vercel.com/ with GitHub.
4. Select **Add New → Project**, then import `sachin-ragav-portfolio`.
5. Framework preset: **Other**.
6. Build Command: leave blank.
7. Output Directory: `.` (or leave the default if Vercel detects the static site).
8. Click **Deploy**. Vercel will provide your public `.vercel.app` URL.

## Deploy with GitHub Pages (alternative)
1. In the GitHub repository, open **Settings → Pages**.
2. Under Build and deployment, choose **Deploy from a branch**.
3. Select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish the site.

## Included
- Four projects with the supplied repository links.
- LinkedIn, GitHub and email links.
- Hackathon runner-up achievement and team details.
- Education details.
- Downloadable PDF résumé at `assets/Sachin_Ragav_Resume.pdf`.
- Responsive mobile navigation and reduced-motion support.

## Accuracy notes
- LinkedIn's publicly indexed page confirms the profile name, Coimbatore location and KPR Institute association, but the full profile could not be accessed. Add any further verified certifications or achievements yourself if desired.
- No school dates, hackathon date, or specific certificate names were provided, so none are invented.
- The EcoRoute-AI repository's current README describes a privacy-focused multi-model AI workspace. The portfolio uses that repository description rather than assuming it is an emissions route planner.
