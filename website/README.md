# Bazel Documentation Website

This is a Docusaurus-based documentation website for the Bazel project, configured with Vercel Web Analytics.

## Features

- **Docusaurus 3**: Modern static site generator for technical documentation
- **Vercel Web Analytics**: Integrated analytics tracking for visitor insights

## Vercel Analytics Integration

This site includes Vercel Web Analytics, which provides privacy-friendly visitor analytics without using cookies.

### Implementation

The analytics are implemented in `src/theme/Root.tsx`, which wraps the entire application with the `<Analytics />` component from `@vercel/analytics/react`.

```tsx
import { Analytics } from '@vercel/analytics/react';

export default function Root({children}) {
  return (
    <>
      {children}
      <Analytics />
    </>
  );
}
```

### How it works

- The `Root.tsx` component is a Docusaurus theme component that wraps all pages
- The `<Analytics />` component automatically tracks page views
- No additional configuration is needed for the Analytics component
- Analytics data will be available in your Vercel dashboard once deployed

### Enabling Analytics in Vercel

1. Deploy this site to Vercel
2. Navigate to your project in the Vercel dashboard
3. Go to Analytics in the sidebar
4. Click "Enable" to activate Web Analytics
5. Redeploy your site if necessary

## Development

```bash
npm start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

## Build

```bash
npm run build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

## Deployment

This site can be deployed to Vercel:

```bash
npm install -g vercel
vercel deploy
```

Or connect your repository to Vercel for automatic deployments on every commit.

## Learn More

- [Docusaurus Documentation](https://docusaurus.io/)
- [Vercel Analytics Documentation](https://vercel.com/docs/analytics)
