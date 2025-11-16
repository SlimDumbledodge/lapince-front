
# La Pince — Frontend

This repository contains the frontend application for "La Pince", a personal finance web app focused on budgeting, transactions and user profiles. The app is built with Next.js and TypeScript and provides authentication, a dashboard, budgeting features, transaction management, notifications and profile configuration.

## Features

- Authentication (sign in / sign up / password reset)
- Dashboard with summaries and charts
- Budget creation and management
- Transaction creation, listing and filters
- Notifications and user profile management
- Responsive UI components and theme support (light / dark)

## Tech Stack

- Next.js (App Router) + React
- TypeScript
- Tailwind CSS (PostCSS)
- NextAuth (authentication)
- Vitest for unit tests
- Radix UI and various UI utilities

## Prerequisites

- Node.js (v18+ recommended)
- npm or yarn

## Install

Open a terminal and run:

```powershell
npm install
```

or with yarn:

```powershell
yarn install
```

## Available Scripts

Run these from the project root.

- `npm run dev` — start development server (Next.js + Turbopack). Example:

```powershell
npm run dev
```

- `npm run build` — build production assets

```powershell
npm run build
```

- `npm run start` — run production server (after `build`)

```powershell
npm run start
```

- `npm run test` — run tests using Vitest

```powershell
npm run test
```

- `npm run lint` — run ESLint

```powershell
npm run lint
```

## Environment Variables

Create a `.env.local` file at the project root and add the environment variables required by the app. Typical variables include (example names — check `app/api` and `auth` usage in the code):

- `NEXTAUTH_URL` — application URL (e.g. `http://localhost:3000`)
- `NEXTAUTH_SECRET` — secret for NextAuth
- `DATABASE_URL` — database connection string (if backend used)

Adjust names and values according to your backend and auth provider setup.

## Project Structure (high level)

- `app/` — Next.js App Router pages and API routes
- `components/` — reusable React components and UI primitives
- `actions/` — client/server actions used by pages (fetchers, helpers)
- `lib/` — utilities and helpers (fetch-with-auth etc.)
- `public/` — static assets
- `types/` — TypeScript type definitions and schemas

## Development tips

- The project uses Tailwind and PostCSS; update styles in `globals.css` and component classes.
- UI components are built to be composable — prefer centralized components in `components/ui`.
- If working on auth flows, check `app/api/auth` and `auth.ts` for NextAuth configuration.

## Testing

Run unit tests with Vitest:

```powershell
npm run test
```

## Contributing

Contributions are welcome. Suggested workflow:

1. Fork the repository and create a feature branch
2. Install dependencies and run the dev server
3. Add tests for new features or bug fixes
4. Open a pull request describing your changes

Follow the existing code style and run the linter before submitting: `npm run lint`.

## License

Specify your license here (e.g. MIT). If not set, add a `LICENSE` file to the repository.

## Contact

For questions about the project, open an issue or contact the repository maintainers.


Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
