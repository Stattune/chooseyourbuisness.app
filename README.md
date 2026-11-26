# ZENVORA

A static storefront website packaged for GitHub and Vercel.

## Deploy to Vercel

1. Extract this ZIP file.
2. Create a new GitHub repository.
3. Upload **all files inside this folder** to the repository root. Do not upload the ZIP itself.
4. In Vercel, choose **Add New → Project** and import that GitHub repository.
5. Use these settings:
   - Framework Preset: **Other**
   - Root Directory: `./`
   - Build Command: leave blank
   - Output Directory: leave blank (or `.` if Vercel requires a value)
   - Install Command: leave blank
6. Click **Deploy**.

## Run locally

You can open `index.html` directly in a browser. If you have Node.js installed, run:

```bash
npm run dev
```

## Important

This package contains the supplied HTML storefront. Interactive demo features do not automatically become production services: real payments, customer accounts, order storage, and newsletter subscriptions require secure backend integrations. Review those before accepting real customer data or payments.
