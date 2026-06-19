# Mehedi - Next.js with Vercel Web Analytics

This is a Next.js project configured with Vercel Web Analytics.

## Features

- ✅ Next.js 16.2.9 with App Router
- ✅ Vercel Web Analytics integrated
- ✅ TypeScript support
- ✅ ESLint configuration
- ✅ Production-ready

## Getting Started

First, install dependencies:

```bash
npm install
```

Then, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Build

To create a production build:

```bash
npm run build
```

To start the production server:

```bash
npm start
```

## Vercel Web Analytics

This project includes Vercel Web Analytics out of the box. The `<Analytics />` component is integrated in the root layout (`app/layout.tsx`).

### How to Enable Analytics on Vercel

1. Deploy your project to Vercel
2. Go to your project's dashboard
3. Navigate to the "Analytics" section
4. Click "Enable" to activate Web Analytics

Once enabled, Vercel will automatically track page views and provide insights in your dashboard.

### Local Development

Analytics work seamlessly in both development and production modes. In development, they run in development mode and won't affect your production metrics.

## Deployment

The easiest way to deploy this Next.js app is to use the [Vercel Platform](https://vercel.com/new).

Check out the [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Analytics Documentation](https://vercel.com/docs/analytics)
- [Vercel Analytics Quickstart](https://vercel.com/docs/analytics/quickstart)
