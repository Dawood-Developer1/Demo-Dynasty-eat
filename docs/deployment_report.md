# Deployment Report — Dynasty Eat & Greet Website Demonstration

## Current Status

The site is structured for GitHub Pages in `site/`. The repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`; its first deployment requires a maintainer to approve the workflow before GitHub will run it.

Expected URL after a successful deployment: `https://dawood-developer1.github.io/Demo-Ajwa-Bakers/`.

## Hosting Details

This is a static site with no build step or backend. `site/index.html` forwards visitors to `site/screens/home/Home.html`. Page links are arranged under `site/screens/` so the navigation paths work when hosted.

Tailwind CSS and fonts load from external CDNs. The ZIP does not include local image files; the pages use externally hosted `lh3.googleusercontent.com` image URLs.

After deployment, verify the site in a private browser window and confirm that the external images load.
