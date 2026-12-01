# La Perla Dental Clinic website

Single-page, bilingual (English / Kuwaiti Arabic) site. Plain HTML, Tailwind (CDN), GSAP + ScrollTrigger and Lenis. No build step; images are embedded in `index.html`.

## Deploy on GitHub Pages
1. Create a new repository on GitHub (for example `laperla-site`).
2. Upload everything in this folder (including the hidden `.github` and `.nojekyll`), or run:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-user>/laperla-site.git
   git push -u origin main
   ```
3. In the repo go to **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Push to `main`. The workflow in `.github/workflows/pages.yml` publishes the site at  
   `https://<your-user>.github.io/laperla-site/`

## Custom domain (optional)
Add a file named `CNAME` containing your domain (e.g. `www.example.com`), then set the domain in **Settings → Pages**.

## Things to update before launch
- Clinic phone / WhatsApp number: search `96599605001` and `+965 9960 5001` in `index.html`.
- Social links and Google Maps links in the footer and Find Us section.
- Replace placeholder content (e.g. any text not supplied by the clinic).
