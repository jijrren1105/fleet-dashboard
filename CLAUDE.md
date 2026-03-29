# CLAUDE.md - Fleet Dashboard

## Project Overview

Fleet Dashboard is a web-based dashboard application for fleet management. The project is currently in its **initial setup phase** and needs to be built out from scratch.

## Repository State

- **Status**: Early-stage / skeleton repository
- **Primary branch**: `main`
- **Remote**: GitHub (`jijrren1105/fleet-dashboard`)

### Current files

| File | Description |
|------|-------------|
| `README.md` | Placeholder readme (title only) |
| `index.html` | Binary/corrupted file (53KB of null bytes) — not usable source code. Should be replaced or removed when setting up the project properly. |

## Development Setup

> **No build tooling or dependencies are configured yet.** The following sections describe conventions to follow as the project is built out.

### Recommended Stack (to be confirmed)

When setting up this project, consider:

- **Package manager**: npm or pnpm
- **Build tool**: Vite (recommended for modern web dashboards)
- **Framework**: React, Vue, or Svelte (TBD based on team preference)
- **Language**: TypeScript preferred for type safety
- **Styling**: Tailwind CSS or CSS Modules

### Getting Started (once set up)

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Run tests
npm test

# Lint code
npm run lint
```

## Project Structure (recommended)

When building out the project, follow this structure:

```
fleet-dashboard/
├── CLAUDE.md              # This file — AI assistant context
├── README.md              # Project documentation
├── package.json           # Dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── vite.config.ts         # Build tool config
├── .gitignore             # Git ignore rules
├── .env.example           # Environment variable template
├── public/                # Static assets
├── src/
│   ├── main.ts            # Application entry point
│   ├── App.tsx             # Root component
│   ├── assets/            # Images, fonts, etc.
│   ├── components/        # Reusable UI components
│   ├── pages/             # Page-level components / views
│   ├── hooks/             # Custom hooks (if React)
│   ├── services/          # API client and service layer
│   ├── store/             # State management
│   ├── types/             # TypeScript type definitions
│   └── utils/             # Utility functions
└── tests/                 # Test files
```

## Conventions for AI Assistants

### General

- Read files before editing them — never assume file contents.
- Keep changes minimal and focused on the task at hand.
- Do not add speculative abstractions, extra error handling, or features beyond what is requested.
- Prefer editing existing files over creating new ones.

### Code Style

- Use TypeScript with strict mode when the project adopts TS.
- Follow the project's linter/formatter configuration once established.
- Use descriptive variable and function names.
- Keep functions small and focused.

### Git Workflow

- Write clear, concise commit messages describing the "why" not just the "what".
- Commit logically grouped changes together.
- Do not commit files containing secrets (`.env`, credentials, API keys).
- Do not force-push or amend published commits without explicit permission.

### Testing

- Write tests for new functionality when a testing framework is configured.
- Run existing tests before committing to ensure nothing is broken.

### Important Notes

- The `index.html` at the root is **not valid source code** — it is a binary file filled with null bytes. It should be replaced with a proper HTML entry point when the project is initialized with a framework.
- There is no `.gitignore` yet. One should be added early to exclude `node_modules/`, `dist/`, `.env`, and other generated/sensitive files.
- No CI/CD pipelines exist. When adding GitHub Actions, place workflows in `.github/workflows/`.
