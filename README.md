# Ghost Studio — GitHub-ready starter

This is a static, multi-page virtual fashion styling website. It is a safe alternative to nudification software: it supports outfit planning and local previews of clothed images, and does not remove clothing, generate nudity, or reconstruct intimate body areas.

## Pages
- `index.html` — home
- `features.html` — feature overview
- `studio.html` — local image preview and styling notes
- `pricing.html` — starter plan page
- `privacy.html` — privacy and responsible-use information

## Upload to GitHub
1. Create a new GitHub repository (for example, `ghost-studio`).
2. Extract this ZIP on your phone or computer.
3. Upload the **contents** of the `ghostnude-safe-studio` folder to the repository root. Make sure `index.html` is at the root, not inside another nested folder.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then save.
7. Wait for GitHub Pages to publish the site. Open the URL shown in the Pages section.

## Supabase setup (not connected yet)
This starter deliberately does not upload images or store user data. To add accounts and private project storage later:

1. Create a Supabase project.
2. Enable the authentication methods you intend to support.
3. Create a **private** Storage bucket (for example, `style-projects`).
4. Add Row Level Security policies so authenticated users can access only their own records and files.
5. Add your Supabase project URL and **anon/public** key through a secure deployment configuration. Never commit a service-role key or other secrets to GitHub.
6. Implement and test upload, deletion, and access-control flows before storing real user images.

## Current limitations
- No AI model is connected.
- The Studio image preview stays in the browser and is not uploaded.
- Pricing is informational; payments are not connected.
- GitHub Pages hosts static files only. A secure server-side AI integration would require a separate backend host or serverless platform.

## Safety
Use only images you own or have clear permission to use. Do not use the product to create intimate or sexualized depictions of another person.
