# Northstar marketing website

A Vue 3 + Vite starter for a responsive marketing site. The contact form is prepared to send leads to a Google Apps Script web app that writes rows to Google Sheets.

## Start locally

```sh
npm install
copy .env.example .env.local
npm run dev
```

Set `VITE_GOOGLE_SHEETS_ENDPOINT` in `.env.local` to the deployed Apps Script web app URL. Restart Vite after changing environment variables.

## Google Sheets connection

The browser should post to a small Apps Script web app, not directly to a sheet using a Google account credential. Deploy an Apps Script project with access configured for your intended audience, then set its deployment URL as `VITE_GOOGLE_SHEETS_ENDPOINT`. The frontend sends JSON containing `name`, `email`, `submittedAt`, and `source`.

The form uses `no-cors`, so the browser cannot confirm whether Apps Script accepted or saved the row; its success message means the request was handed off. For reliable delivery, validation, spam protection, or detailed error handling, put a server-side endpoint in front of Sheets.

## Project layout

```text
src/
  components/
    FeatureSection.vue  # Approach/features section
    HeroSection.vue     # Main hero content and artwork
    LeadForm.vue        # Lead capture and Sheets endpoint request
    SiteFooter.vue
    SiteHeader.vue
  App.vue               # Page composition and sample content
  main.js               # Vue entry point
  styles.css            # Global styles and responsive layout
index.html
vite.config.js
```

Replace the Northstar sample brand, copy, colors, and feature data with your business content.
