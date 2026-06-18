# Teqnovation Website

This folder is the deployable static website.

## Files

- `index.html` - homepage
- `privacy-policy.html` - privacy policy
- `terms-of-service.html` - terms of service
- `assets/teqnovation-logo.png` - cleaned transparent website logo
- `assets/teqnovation-logo-original.png` - original extracted logo before background cleanup

## Publish

Upload the contents of this folder to your web host or drag the folder into Netlify/Vercel static hosting. The current SEO metadata assumes the public domain will be `https://teqnovation.co.ke/`.

The contact form and assistant currently open WhatsApp with the visitor's details. The site also stores recent lead intent locally in the visitor's browser so the flow can be tested without a backend. Add a real CRM/form endpoint in `SITE_CONFIG.leadEndpoint` inside `index.html` when you are ready to store leads centrally.

Before launch, add real LinkedIn/GitHub URLs if Teqnovation has public profiles for them, and update the domain in `index.html`, `robots.txt`, and `sitemap.xml` if the final domain spelling changes.
