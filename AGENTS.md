# AGENTS.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a SvelteKit application that displays a user's GitHub pull requests. It's deployed to Cloudflare Workers using server-side rendering with HTTP caching.

## Common Commands

```bash
# Install dependencies (requires pnpm)
pnpm install

# Start development server
pnpm dev

# Build for production
pnpm build

# Preview production build
pnpm preview

# Type checking
pnpm check

# Lint code
pnpm lint

# Fix linting issues
pnpm format

# Deploy to Cloudflare Workers
pnpm deploy
```

## Before committing

Run `pnpm format` (it runs `pnpm lint --fix`), then `pnpm check`, and fix any errors before committing or opening a pull request.

## Architecture

### Data Flow

1. **Server-side rendering**: GitHub data is fetched through SvelteKit remote functions (`query`) in `src/lib/api.remote.ts`
2. **Cloudflare Workers deployment**: Site is deployed via `@sveltejs/adapter-cloudflare` with wrangler.jsonc config
3. **HTTP caching**: Workers Cache (enabled via `cache.enabled` in wrangler.jsonc) caches full responses at the edge for 1 hour based on `cache-control` headers set in `src/hooks.server.ts` — cache hits are served without invoking the Worker

### Key Components

- **GitHub API client**: `src/lib/octokit.server.ts` manages Octokit instance (optional auth token)
- **Data layer**: `src/lib/api.remote.ts` contains the GitHub API remote functions (`getUser`, `getPRs`, `getCurrentTime`), used by the page components and `src/routes/feed.xml/+server.ts`
- **Type-safe routes**: Generated in `src/lib/ROUTES.ts` via vite-plugin-kit-routes
- **Configuration**: Site settings (domain, repo, username, `includeYourOwnPRs`, glob-based `hideList`) in `vite.config.ts` under `kitRoutes.LINKS`

### Styling

- Uses UnoCSS (atomic CSS) with Svelte extractor
- Dark mode support via svelte-fancy-darkmode
- Custom animations defined in `uno.config.ts`

#### UnoCSS Attributify Mode Guidelines

When using UnoCSS Attributify mode in Svelte:

1. **Avoid colon syntax in attribute names**: `dark:bg-gray-800` is not valid as an attribute name
2. **Use bg attribute syntax**: `bg='gray-100 dark:gray-800'` instead of `bg-gray-100 dark:bg-gray-800`
3. **Add svelte-ignore comments**: Use `<!-- svelte-ignore element_invalid_self_closing_tag -->` for self-closing div tags
4. **Examples**:

   ```svelte
   <!-- ❌ Wrong: causes Svelte directive confusion -->
   <div bg-gray-100 dark:bg-gray-800 />

   <!-- ✅ Correct: use bg attribute with proper syntax -->
   <!-- svelte-ignore element_invalid_self_closing_tag -->
   <div bg='gray-100 dark:gray-800' />
   ```

### Deployment Platform

This application runs on Cloudflare Workers, not a traditional Node.js server. This affects:

- Available APIs (use Cloudflare Workers APIs, not Node.js APIs)
- Caching strategy (Workers Cache sits in front of the Worker and caches whole responses via `cache-control` headers — no manual Cache API calls needed)
- Runtime environment (edge computing, not server)

### Environment Variables

- `GITHUB_TOKEN` (optional): Increases GitHub API rate limit from 60 to 5000 requests/hour

## Development Guidelines

- Use fish shell instead of bash for all commands
- Keep commits small and meaningful with detailed messages
- Use English for all commit messages, code comments, and documentation
- Avoid pushing directly to main branch - create feature branches and PRs instead
- When creating PRs with fish shell, avoid HEREDOC syntax and use direct string passing
- For multiline git commits, use multiple `-m` flags instead of embedded newlines

## Tools Available

- `rg` - fast grep replacement for searching code
- `fd` - fast find replacement for file discovery
- `bat` - cat replacement with syntax highlighting
- `eza` - ls replacement with git integration
- `bunx` - npx replacement for running packages
- `jq` - JSON processor for API responses
- `typos` - spell checker for documentation
