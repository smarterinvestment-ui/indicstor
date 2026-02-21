# CLAUDE.md — AI Assistant Guide for `indicstor`

This file provides guidance for AI assistants (Claude and others) working on
this repository. Keep it up-to-date as the codebase evolves.

---

## Project Overview

**Repository:** `smarterinvestment-ui/indicstor`
**Remote:** `http://local_proxy@127.0.0.1:30541/git/smarterinvestment-ui/indicstor`

`indicstor` is a UI project within the `smarterinvestment-ui` organisation.
Update this section once the stack and purpose are established.

---

## Repository State

> **Note:** This repository was initialised empty. Update the sections below as
> source files, configuration, and tooling are added.

---

## Directory Structure

```
indicstor/
├── CLAUDE.md          # This file — AI assistant guide
└── ...                # Project files (to be added)
```

Update this tree whenever significant directories or files are introduced.

---

## Technology Stack

Populate this section once the stack is decided:

- **Language / Runtime:** (e.g. TypeScript, Node 20)
- **Framework:** (e.g. React 18, Next.js 14, Vue 3)
- **Styling:** (e.g. Tailwind CSS, CSS Modules)
- **State management:** (e.g. Zustand, Redux Toolkit)
- **Testing:** (e.g. Vitest, Jest, Playwright, Cypress)
- **Linter / Formatter:** (e.g. ESLint, Prettier, Biome)
- **Package manager:** (e.g. pnpm, npm, yarn)
- **Build tool:** (e.g. Vite, Webpack, Turbopack)

---

## Development Workflows

### Initial Setup

```bash
# Clone the repository
git clone http://local_proxy@127.0.0.1:30541/git/smarterinvestment-ui/indicstor
cd indicstor

# Install dependencies (update command to match chosen package manager)
pnpm install   # or: npm install / yarn install
```

### Running the Development Server

```bash
# Start dev server (update command when tooling is confirmed)
pnpm dev
```

### Running Tests

```bash
pnpm test          # unit tests
pnpm test:e2e      # end-to-end tests (if configured)
```

### Linting and Formatting

```bash
pnpm lint          # check for lint errors
pnpm lint --fix    # auto-fix lint errors
pnpm format        # run formatter
```

### Building for Production

```bash
pnpm build
pnpm preview       # preview production build locally
```

---

## Git Conventions

### Branch Naming

| Purpose | Pattern | Example |
|---------|---------|---------|
| AI-assisted work | `claude/<session-slug>` | `claude/claude-md-mlwl37hz2kgccnlf-tEhUO` |
| Feature work | `feat/<short-description>` | `feat/add-portfolio-chart` |
| Bug fixes | `fix/<short-description>` | `fix/nav-overflow` |
| Chores / tooling | `chore/<short-description>` | `chore/upgrade-deps` |
| Release | `release/<version>` | `release/v1.2.0` |

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

[optional body]

[optional footer]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`

**Examples:**
```
feat(dashboard): add portfolio performance chart
fix(auth): handle expired token redirect
docs(readme): add setup instructions
chore(deps): upgrade react to 18.3
```

### Pull Request Guidelines

- PRs must target `main` (or `develop` if a gitflow model is used).
- Every PR should have a concise title following the commit convention.
- Include a description that covers **what** changed and **why**.
- All CI checks must pass before merge.
- Prefer squash-merge to keep `main` history linear.

### Protected Branches

- `main` — production-ready code; no direct pushes.
- `develop` (if used) — integration branch; no direct pushes.

---

## Code Conventions

Populate these as the codebase is established:

### File & Folder Naming

- Components: `PascalCase.tsx` (e.g. `PortfolioCard.tsx`)
- Utilities / helpers: `camelCase.ts` (e.g. `formatCurrency.ts`)
- Hooks: `use<Name>.ts` (e.g. `usePortfolio.ts`)
- Test files: co-locate with source as `<name>.test.ts` or `<name>.spec.ts`

### Import Order

1. Node built-ins
2. Third-party packages
3. Internal aliases (e.g. `@/components/...`)
4. Relative imports

Use the linter/formatter to enforce this automatically.

### TypeScript

- Prefer explicit return types on exported functions.
- Avoid `any`; use `unknown` with type guards when the type is truly unknown.
- Export types/interfaces from a `types.ts` file within each feature directory.

---

## Environment Variables

Document required environment variables here as they are introduced:

```
# .env.example (do not commit real secrets)
VITE_API_BASE_URL=https://api.example.com
```

Never commit `.env` files containing real credentials. Use `.env.example` as a
template.

---

## CI / CD

Describe the CI pipeline here once configured:

- **CI provider:** (e.g. GitHub Actions, GitLab CI, Gitea Actions)
- **Checks on PR:** lint, type-check, unit tests
- **Deployment targets:** (e.g. staging on merge to `develop`, production on tag)

---

## Key Files Reference

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guide (this file) |
| `package.json` | Project metadata and scripts |
| `tsconfig.json` | TypeScript configuration |
| `.eslintrc.*` | ESLint rules |
| `.prettierrc` | Prettier formatting rules |
| `vite.config.ts` | Vite build configuration |

---

## Notes for AI Assistants

- **Always read files before editing.** Never modify a file based on assumptions.
- **Keep changes minimal and focused.** Fix only what is asked; avoid unrelated
  refactors.
- **No unsolicited documentation.** Do not add comments or docstrings to code
  you did not change.
- **Update this file** whenever the project structure, stack, or conventions
  change significantly.
- **Prefer editing existing files** over creating new ones.
- **Security:** Never commit secrets, credentials, or API keys.
- **Branch discipline:** All AI-assisted work goes on `claude/<session-slug>`
  branches; push to `main` only via PR.
