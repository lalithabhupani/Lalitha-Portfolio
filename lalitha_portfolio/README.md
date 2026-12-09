# Bhupani Venkata Siva Lalitha — Portfolio

A responsive, single-page personal portfolio built with plain HTML, CSS and JavaScript.

## Run locally

Open `index.html` in a browser. No build tools or dependencies are required. Google Fonts are loaded online; system fallback fonts are included.

## Resume and certificates

The resume is included at `assets/resume.pdf`. Three certificate PDFs are included in `assets/certificates/` and are linked from their matching cards in the Certifications section:
- Introduction to Artificial Intelligence — Infosys Springboard
- Introduction to Cloud Computing — Infosys Springboard
- Machine Learning with Python — IBM SkillsBuild

The remaining three certificate cards are listed but are not clickable until their certificate files are added.

## Add your actual social profile URLs

The supplied resume contains the profile labels `vslalitha-linkedin` and `lalithabhupani-github`, but not their full profile URLs. To avoid publishing guessed destinations, the Contact section currently displays these labels as text. Once you have the exact URLs, replace each corresponding `<p class="profile-pending">...</p>` in `index.html` with an anchor.

## Publish with GitHub Pages

1. Upload `index.html`, `style.css`, `script.js`, `README.md`, and the `assets` folder to your repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. GitHub Pages will provide the published website URL after deployment.
