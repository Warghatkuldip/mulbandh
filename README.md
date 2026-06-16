# 🌿 Mulbandh

[![Vercel Deployment](https://img.shields.io/badge/vercel-deployed-success?style=flat-square&logo=vercel&logoColor=white&color=000000)](https://vercel.com)
[![Framework: Vite/React](https://img.shields.io/badge/framework-React%20%2F%20Vite-blue?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

A modern, high-performance web application designed for seamless user experience and robust routing architecture.

---

## 🚀 Troubleshooting Vercel 404 (NOT_FOUND)

If you are experiencing a `404: NOT_FOUND` error upon deploying this repository to Vercel, it is typically caused by Single Page Application (SPA) client-side routing. 

### The Root Cause
When a user refreshes or directly visits a deep route (e.g., `/dashboard` or `/about`), Vercel looks for a physical static file at that path (like `dashboard.html`). Because Vite apps bundle everything into a single `index.html`, Vercel returns a `NOT_FOUND` error.

### Quick Fix
Ensure there is a `vercel.json` file in your **root directory** to rewrite all incoming traffic back to your main entry point:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
