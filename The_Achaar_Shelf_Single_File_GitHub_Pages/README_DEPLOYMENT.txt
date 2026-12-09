THE ACHAAR SHELF — SINGLE-FILE STATIC WEBSITE

Files
-----
index.html
  The complete website in one self-contained HTML file:
  - all 298 curated recipe entries across 36 States/UTs
  - interactive India map and State/UT search
  - recipe browsing, vegetarian/non-vegetarian filters, saved jars and print view
  - “Share your Achaar ki Katori” contribution form

No build step, npm install, Netlify Function, or paid hosting credit is required.

FREE DEPLOYMENT WITH GITHUB PAGES
---------------------------------
1. Sign in to GitHub and create a new repository (for example: the-achaar-shelf).
2. Upload index.html to the repository root. Keep the filename exactly index.html.
3. Open the repository's Settings > Pages.
4. Under Build and deployment, choose “Deploy from a branch”.
5. Select the main branch and /(root), then Save.
6. Wait for GitHub Pages to publish the site. The Pages screen will show the public URL.

COMMUNITY RECIPE STORAGE LIMITATION
-----------------------------------
The Share your Achaar ki Katori form works without a backend and adds a submitted
recipe as a jar on the same browser/device using localStorage. It persists in that
browser on that device. It does NOT publish submissions to all visitors or sync
between devices. Global shared submissions require a shared database or server
service; static HTML alone cannot provide that capability.

RECIPE EDITORIAL NOTE
---------------------
The curated recipes and source/editorial notes are embedded in index.html.
Entries without an individual source are identified in their recipe detail view
as regional/home-style drafts or editorial adaptations rather than independently
verified canonical formulas. Do not infer shelf stability from oil coverage alone.
