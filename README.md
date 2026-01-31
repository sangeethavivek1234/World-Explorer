# World Explorer

A Next.js application showcasing geography and world exploration, powered by Vercel Speed Insights.

## Features

- Built with Next.js 14 (App Router)
- TypeScript support
- Vercel Speed Insights integration for performance monitoring
- Responsive design
- Modern React patterns

## Getting Started

First, install the dependencies:

```bash
npm install
# or
yarn install
# or
pnpm install
```

Then, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Speed Insights

This project includes Vercel Speed Insights for real-time performance monitoring. The `SpeedInsights` component is integrated in the root layout at `app/layout.tsx`.

### How it works

The Speed Insights component automatically tracks:
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)
- Cumulative Layout Shift (CLS)
- First Input Delay (FID)
- Time to First Byte (TTFB)

Once deployed to Vercel, you can view these metrics in the Vercel dashboard under the Speed Insights tab.

## Deployment

The easiest way to deploy this Next.js app is to use the [Vercel Platform](https://vercel.com/new).

```bash
vercel deploy
```

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Speed Insights Documentation](https://vercel.com/docs/speed-insights)
- [React Documentation](https://react.dev)
