# Shakeeb Khan — Portfolio

Personal portfolio of Shakeeb Khan, Mechanical & Sheet Metal Design Engineer.

## Run locally
Serve the folder with any static server (opening index.html directly from disk may block scripts):

    npx serve .
    # or
    python -m http.server 8000

## Deploy on GitHub Pages
1. Push these files to the root of a repository.
2. Settings → Pages → Source: "Deploy from a branch" → branch `main`, folder `/ (root)`.
3. The site will be live at https://<username>.github.io/<repo>/

## Structure
- index.html — the page (markup + logic)
- js/support.js — page runtime
- js/ds-bundle.js, css/styles.css — design tokens and components
- assets/ — portrait, project images, CV and certificates
