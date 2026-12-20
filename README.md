# AI Business Management Dashboard

This is a static HTML dashboard for deployment on Vercel.

## Deploy

1. Extract this ZIP file.
2. In Vercel, create a new project and import the extracted folder through a Git repository, or deploy the folder using the Vercel CLI (`vercel`).
3. No build command or environment variables are required.
4. `index.html` is the site entry point.

The dashboard stores data in the browser's localStorage. Data is local to each browser/device and is not synced between users. Chart.js is loaded from a CDN, so charts need an internet connection.
