# Next.js E-Commerce App

A modern, high-performance e-commerce application built with Next.js and connected to Shopware for catalog and commerce data.

## Overview

This project is my headless storefront implementation focused on performance, SEO, and a smooth shopping experience across devices.

## Tech Stack

- Next.js (App Router)
- React Server Components and Suspense
- Server Actions
- Tailwind CSS
- Shopware Store API via `@shopware/api-client`
- Vercel-ready deployment setup

## Features

- Product listing and product detail pages
- Dynamic routing with SEO-friendly metadata
- Cart and storefront context integration
- Optimized server-rendered pages for speed
- Light/dark mode based on system preferences
- Dynamic Open Graph image support

## Prerequisites

Before running this app, make sure you have:

- Node.js 18+ and `pnpm`
- A running Shopware 6 instance
- A valid Shopware Store API access token

## Local Development

1. Install dependencies:

```bash
pnpm install
```

2. Copy environment template and configure values:

```bash
cp .env.example .env
```

3. Start the development server:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Environment Variables

Key variables used by this app:

- `SHOPWARE_STORE_DOMAIN` - your Shopware domain (without `https://`)
- `SHOPWARE_ACCESS_TOKEN` - sales channel access token from Shopware Admin
- `SHOPWARE_USE_SEO_URLS` - set to `"true"` to enable SEO URLs

Example:

```env
SHOPWARE_STORE_DOMAIN=demo-frontends.shopware.store
SHOPWARE_ACCESS_TOKEN=your_public_access_token
SHOPWARE_USE_SEO_URLS=true
```

## Shopware Setup Notes

- Ensure at least one Storefront Sales Channel exists.
- Use the Sales Channel access token for Store API calls.
- Keep your `.env` file private and never commit secrets.

## Checkout

This app is ready for either:

- redirecting users to native Shopware checkout, or
- implementing a full custom headless checkout flow through Store API endpoints.

## Deployment

This project is optimized for Vercel deployment.

Recommended flow:

1. Connect repository to Vercel
2. Configure environment variables in project settings
3. Deploy and verify storefront + API connectivity

## License

This project is for personal development and portfolio use unless otherwise specified.
