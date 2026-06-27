# [recipes]

[![Vercel](https://img.shields.io/badge/deployed%20on-vercel-000?logo=vercel)](https://vercel.com/)
[![License: WTFPL](https://img.shields.io/badge/license-WTFPL-green.svg)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/derekified/recipes?label=last%20commit)](https://github.com/derekified/recipes/commits/main)
[![Stack](https://img.shields.io/badge/stack-Next.js%20%7C%20Supabase%20%7C%20Tailwind%20CSS%20%7C%20Spoonacular-blueviolet?logo=next.js)](https://nextjs.org/)

`[recipes]` is a community recipe app for discovering dishes, sharing your own creations, saving favorites, and finding inspiration through AI-assisted suggestions and Spoonacular-powered recipe data.

## What it does

- Browse community recipes, AI recipes, and Spoonacular results.
- Search and filter recipes by cuisine, diet, and cooking time.
- Create and edit recipes with ingredients, instructions, images, and nutrition data.
- Star recipes, follow users, block users, report content, and manage account settings.
- Build shopping lists and use recipe-adjacent tools like timers.
- Moderate users, reports, warnings, and bans through admin screens.
- Support direct recipe sharing and messaging between users.

## Tech stack

- [Next.js 14](https://nextjs.org/) with the Pages Router
- [React 18](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Supabase](https://supabase.com/) for Postgres, Auth, Storage, and server-side operations
- [Spoonacular API](https://spoonacular.com/food-api) for external recipe data
- [Vercel](https://vercel.com/) for deployment

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm
- A Supabase project
- A Spoonacular API key if you want external recipe search and imports

### Installation

```bash
git clone https://github.com/derekified/recipes.git
cd recipes
npm install
```

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
NEXT_PUBLIC_SPOONACULAR_API_KEY=your-spoonacular-api-key

# Used by server-side admin scripts and protected API routes.
SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key

# Optional. Used when the app needs to build absolute URLs.
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

For database tables, storage buckets, Row Level Security notes, and API details, see [SUPABASE_AND_API_DOCS.md](./SUPABASE_AND_API_DOCS.md).

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Available scripts

```bash
npm run dev                  # Start the local Next.js development server
npm run build                # Create a production build
npm run start                # Start the production server
npm run lint                 # Run Next.js linting
npm run fix-profiles-rls     # Apply profile RLS fixes
npm run migrate-admin-users  # Run the admin-user migration script
```

Additional recipe data maintenance scripts live in [`scripts/`](./scripts).

## Project structure

```text
src/
  components/      Shared UI components and feature-specific widgets
  contexts/        React context providers
  hooks/           Reusable React hooks
  lib/             Supabase clients, API helpers, recipe utilities, and integrations
  middleware/      Route and permission middleware helpers
  pages/           Next.js pages and API routes
  styles/          Global styles
  types/           Shared TypeScript types
  utils/           Small utility helpers
scripts/           Supabase and Spoonacular maintenance scripts
public/            Static assets
```

## Supabase notes

The app expects Supabase Auth, database tables for recipes/profiles/social features, and a `recipe-images` storage bucket. Admin and maintenance flows may require `SUPABASE_SERVICE_ROLE_KEY`; keep that key server-side only and never expose it in client code.

## Deployment

The app is designed to run on Vercel:

1. Import the repository into Vercel.
2. Add the same environment variables used locally.
3. Configure Supabase Auth redirect URLs for your production domain.
4. Deploy.

## License

This project is licensed under the [WTFPL](LICENSE).
