# Advisor Wallet

A full-stack TypeScript monorepo powered by Turborepo, featuring NestJS backend and React frontend.

## Tech Stack

- **Monorepo**: [Turborepo](https://turborepo.dev/) for build orchestration
- **Package Manager**: [pnpm](https://pnpm.io/) with workspace support
- **Backend**: [NestJS](https://nestjs.com/) - Progressive Node.js framework
- **Frontend**: [React](https://react.dev/) + [Vite](https://vitejs.dev/)
- **Language**: [TypeScript](https://www.typescriptlang.org/) throughout

## Getting Started

Install dependencies:

```sh
pnpm install
```

Start development servers:

```sh
pnpm run dev
```

This will start:
- API server at `http://localhost:3000` (NestJS)
- Web app at `http://localhost:5173` (Vite + React)

## What's inside?

This Turborepo includes the following packages/apps:

### Apps and Packages

- `api`: a [NestJS](https://nestjs.com/) REST API server
- `web`: a [React](https://react.dev/) + [Vite](https://vitejs.dev/) application
- `@repo/ui`: a shared React component library used by `web`
- `@repo/eslint-config`: shared `eslint` configurations
- `@repo/typescript-config`: shared `tsconfig.json` files used throughout the monorepo

Each package/app is 100% [TypeScript](https://www.typescriptlang.org/).

### Utilities

This Turborepo has some additional tools already setup for you:

- [TypeScript](https://www.typescriptlang.org/) for static type checking
- [ESLint](https://eslint.org/) for code linting
- [Prettier](https://prettier.io) for code formatting

## Available Scripts

### Development

Start all apps in development mode:

```sh
pnpm run dev
```

Start specific app:

```sh
pnpm run dev --filter=web   # Frontend only
pnpm run dev --filter=api   # Backend only
```

### Build

Build all apps and packages:

```sh
pnpm run build
```

Build specific app:

```sh
pnpm run build --filter=api
```

### Lint

Run linting across all packages:

```sh
pnpm run lint
```

### Type Check

Check TypeScript types:

```sh
pnpm run check-types
```

### Format

Format code with Prettier:

```sh
pnpm run format
```

## Project Structure

```
advisor-wallet/
├── apps/
│   ├── api/          # NestJS backend
│   └── web/          # React + Vite frontend
├── packages/
│   ├── ui/           # Shared React components
│   ├── eslint-config/    # Shared ESLint configs
│   └── typescript-config/ # Shared TypeScript configs
└── turbo.json        # Turborepo configuration
```

## Turborepo Features

This monorepo uses Turborepo for:
- **Parallel execution**: Run tasks across multiple packages simultaneously
- **Smart caching**: Never rebuild the same code twice
- **Task pipelines**: Define dependencies between tasks
- **Remote caching**: Share build cache with your team (optional)

## Useful Links

Learn more about the power of Turborepo:

- [Tasks](https://turborepo.dev/docs/crafting-your-repository/running-tasks)
- [Caching](https://turborepo.dev/docs/crafting-your-repository/caching)
- [Remote Caching](https://turborepo.dev/docs/core-concepts/remote-caching)
- [Filtering](https://turborepo.dev/docs/crafting-your-repository/running-tasks#using-filters)
- [Configuration Options](https://turborepo.dev/docs/reference/configuration)
- [CLI Usage](https://turborepo.dev/docs/reference/command-line-reference)
