# Roam

Roam is a personal finance application built with Expo and React Native. The project uses Expo Router, TypeScript, Clerk and Supabase.

## Getting started

Install the dependencies and start the Expo development server:

```sh
npm install
npm start
```

Create a local `.env` file with your own Clerk and Supabase project settings:\n\n```dotenv\nEXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key\nEXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co\nEXPO_PUBLIC_SUPABASE_KEY=your_supabase_publishable_key\n```\n\nConfigure Supabase to accept the Clerk-issued access token and set row-level security policies for every exposed table. The app passes a Clerk token to Supabase for authenticated requests. Expo public environment variables are included in client builds: use a publishable key, never a service-role or secret key.

## Project structure

- `src/app` contains Expo Router screens.
- `src/components` contains shared UI components.
- `src/hooks`, `src/store`, `src/types` and `src/utils` contain application logic and supporting code.

## Status

This is a work in progress. Setup requirements and screenshots will be expanded as the application evolves.

## License

See [LICENSE](LICENSE).
