# Huf Documentation

This directory contains the Nextra-based documentation for Huf.

## Development

To run the documentation locally (Node.js 20 or later, Yarn):

```bash
cd docs
yarn install
yarn dev
```

The documentation will be available at `http://localhost:3000`.

## Building

```bash
cd docs
yarn build
```

`yarn build` runs `next build` (a static export to `docs/out/`) and then indexes the output with Pagefind. The GitHub Pages workflow in `.github/workflows/pages.yml` runs `yarn build:pages` and publishes `docs/out/`.

## Structure

- `app/` - Next.js app directory
  - `page.mdx` - Homepage
  - `docs/` - Documentation pages
    - `installation/` - Installation guide
    - `quick-start/` - Quick start guide
    - `concepts/` - Agents, tools, triggers, conversations, providers and interfaces
    - `guides/` - Creating, running, managing and monitoring agents
    - `tools/` - Built-in tools, custom tools and publishing tools
    - `use-cases/` and `examples/` - Example agents
    - `development/` - Development guide
- `theme.config.jsx` - Nextra theme configuration
- `next.config.js` - Next.js configuration

## Content Guidelines

- Focus on users, not developers (except in Development section)
- Use clear, simple language
- Provide step-by-step instructions
- Include examples and use cases
- Reference Frappe documentation where appropriate
