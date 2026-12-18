# Deployment Report — Dynasty Eat & Greet Website Demonstration

## Current Status

GitHub Pages is enabled and configured to publish the `main` branch root. `index.html` forwards visitors to `screens/home/Home.html`.

Expected URL after a successful deployment: `https://dawood-developer1.github.io/Demo-Ajwa-Bakers/`.

## Hosting Details

This is a static site with no build step or backend. Page files are arranged under `screens/` so the navigation paths work when hosted.

Tailwind CSS and fonts load from external CDNs. The ZIP does not include local image files; the pages use externally hosted `lh3.googleusercontent.com` image URLs.

After deployment, verify the site in a private browser window and confirm that the external images load.
