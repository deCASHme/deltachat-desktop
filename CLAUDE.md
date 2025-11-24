# Delta Chat Desktop - AI Assistant Guide

This document provides comprehensive guidance for AI assistants working on the Delta Chat Desktop codebase. It outlines the project structure, development workflows, coding conventions, and best practices specific to this project.

## Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Technology Stack](#technology-stack)
- [Development Workflow](#development-workflow)
- [Coding Conventions](#coding-conventions)
- [Testing Guidelines](#testing-guidelines)
- [Git Workflow](#git-workflow)
- [Common Tasks](#common-tasks)
- [Important Files and Locations](#important-files-and-locations)
- [Architecture Patterns](#architecture-patterns)

## Project Overview

Delta Chat Desktop is a desktop email chat application built on top of the Delta Chat core library. The project supports three different runtime targets:

1. **Electron** (default) - Production-ready, deployed to app stores, used by most users
2. **Tauri** (WIP) - Modern alternative to Electron with better performance and smaller footprint
3. **Browser** (experimental) - Web-based version with webserver component for testing

### Key Characteristics

- **Monorepo structure** using pnpm workspaces
- **Multi-target architecture** with shared frontend code
- **Type-safe** TypeScript codebase
- **React-based UI** with CSS modules for styling
- **JSON-RPC communication** with Delta Chat core
- **GPL-3.0-or-later** licensed

## Repository Structure

```
deltachat-desktop/
├── .github/workflows/          # CI/CD GitHub Actions
├── _locales/                   # Translation files
│   ├── _languages.json         # Language definitions with native names
│   └── _untranslated_en.json   # Experimental translation keys
├── bin/                        # Build scripts and developer tools
├── docs/                       # Developer documentation
│   ├── DEVELOPMENT.md          # Development guide
│   ├── STYLES.md              # CSS/SCSS guidelines
│   ├── LOGGING.md             # Logging system documentation
│   ├── E2E-TESTING.md         # E2E testing guide
│   └── UPDATE_CORE.md         # Core update instructions
├── images/                     # Application icons and images
├── packages/
│   ├── e2e-tests/             # Playwright E2E tests
│   ├── frontend/              # Shared React UI code
│   │   ├── src/
│   │   │   ├── components/    # React components
│   │   │   ├── contexts/      # React contexts
│   │   │   ├── hooks/         # Custom React hooks
│   │   │   ├── stores/        # State management
│   │   │   └── system-integration/
│   │   ├── scss/              # Global stylesheets
│   │   ├── themes/            # Color themes
│   │   └── static/            # Static frontend assets
│   ├── runtime/               # Runtime abstraction interface
│   ├── shared/                # Shared code between packages
│   ├── target-browser/        # Browser-specific implementation
│   ├── target-electron/       # Electron-specific implementation
│   │   ├── src/              # Electron main process code
│   │   └── runtime-electron/ # Electron runtime implementation
│   └── target-tauri/         # Tauri-specific implementation
├── static/
│   ├── fonts/                 # Font files
│   ├── help/                  # Help documentation (multi-language)
│   └── xdcs/                  # Internal extension files
├── CHANGELOG.md               # Auto-generated from commits
├── CONTRIBUTING.md            # Contribution guidelines
├── cliff.toml                 # Changelog generation config
├── eslint.config.js           # ESLint configuration
├── package.json               # Root package with workspace scripts
└── pnpm-workspace.yaml        # PNPM workspace configuration
```

## Technology Stack

### Core Technologies

- **Node.js**: ^22 (strict requirement)
- **pnpm**: >=9.6.0 (package manager)
- **TypeScript**: ^5.9.2
- **React**: ^19.2.0
- **Electron**: Latest stable (for electron target)
- **Tauri**: Latest (for tauri target)

### Build Tools

- **esbuild**: Fast JavaScript bundler
- **sass**: SCSS compilation
- **TypeScript Compiler (tsc)**: Type checking
- **Prettier**: Code formatting
- **ESLint**: Linting with TypeScript support

### Key Dependencies

- `@deltachat/jsonrpc-client`: Communication with Delta Chat core
- `@deltachat/stdio-rpc-server`: RPC server for core
- React ecosystem (react-dom, react-window, etc.)
- CSS Modules for component styling

### Development Tools

- **git-cliff**: Changelog generation from conventional commits
- **Playwright**: E2E testing
- **Mocha & Chai**: Unit testing
- **Transifex**: Translation management

## Development Workflow

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/deltachat/deltachat-desktop.git
cd deltachat-desktop

# Install pnpm globally if needed
npm i -g pnpm

# Install dependencies
pnpm install

# Build the app
pnpm -w build:electron

# Start the application
pnpm -w start:electron
```

### Development Commands

**Running in development mode:**
```bash
# Start with rebuild on changes (recommended)
pnpm dev                    # Same as pnpm dev:electron

# OR use watch mode (two terminals needed):
# Terminal 1: Watch for changes
pnpm -w watch:electron

# Terminal 2: Run the app
pnpm -w start:electron
# Then press F5/Cmd+R in dev console after changes
```

**Code quality checks:**
```bash
pnpm -w check              # Run all checks
pnpm -w check:types        # TypeScript type checking
pnpm -w check:lint         # ESLint checks
pnpm -w check:format       # Prettier format checking

pnpm -w fix                # Auto-fix linting and formatting
pnpm -w fix:lint           # Auto-fix ESLint issues
pnpm -w fix:format         # Auto-fix Prettier formatting
```

**Testing:**
```bash
pnpm -w test               # Run unit tests
pnpm -w e2e                # Run E2E tests (builds browser target first)
```

**Other targets:**
```bash
pnpm -w dev:tauri          # Development with Tauri
pnpm -w start:browser      # Start browser target
pnpm -w start:webserver    # Start webserver for browser target
```

### Watch Mode Development Flow

1. Start watch mode: `pnpm -w watch:electron`
2. In another terminal: `pnpm -w start:electron`
3. Make changes to frontend code in `packages/frontend/src/`
4. Press `F5` or `Cmd+R` in the Electron dev console to reload
5. **Note**: Changes to main process require rebuild and app restart

### Translations

```bash
pnpm -w translations:update    # Pull from Transifex and convert
pnpm -w translations:pull      # Pull from Transifex only
pnpm -w translations:convert   # Convert translations
```

For experimental strings, add to `_locales/_untranslated_en.json`.

## Coding Conventions

### General Principles

1. **Avoid over-engineering**: Make only requested changes, don't add unnecessary features
2. **No premature optimization**: Keep code simple and readable
3. **Consistency over paradigms**: Match existing code style in files you modify
4. **One thing per PR**: Don't mix refactoring with feature changes
5. **Embrace existing style**: Follow the conventions in the files you're editing

### TypeScript Guidelines

- Use TypeScript for all new code
- Prefer explicit types over `any` when possible (but `@typescript-eslint/no-explicit-any` is off)
- Use `_` prefix for intentionally unused variables (e.g., `_unusedParam`)
- Namespace usage is allowed (`@typescript-eslint/no-namespace` is off)

### React Guidelines

- Use functional components with hooks
- CSS Modules for component styling (see [CSS Guidelines](#css-guidelines))
- PropTypes validation is disabled (use TypeScript interfaces instead)
- Follow React Hooks rules (enforced by eslint)

### CSS Guidelines

**CSS Modules approach:**
- Every component has its own `styles.module.css` or `styles.module.scss`
- File lives next to the component
- Import as: `import styles from './styles.module.css'`
- Goal: Component style isolation to prevent side effects
- **Prefer repetition over DRY** in styles

**Naming:**
- Class names: `camelCase` (e.g., `.searchInput`)
- CSS variables: `snake-case` for new code, camelCase for legacy (e.g., `--border_radius`)
- Component class matches React component (e.g., `SearchInput` → `.searchInput`)
- Sub-classes can have short local names (`.active`, `.warning`)

**Best practices:**
- Prefer `padding-top`, `padding-bottom` over `padding` (except when only padding is needed)
- Use logical properties for RTL support: `padding-inline-end` instead of `padding-right`
- Avoid `!important` whenever possible
- Avoid inline styles unless dynamically set via JS
- Prefer `0` over `0px`
- CSS over SCSS when possible (CSS now supports nesting and variables)

**Structure ordering:**
1. Variables (`--borderRadius`, `$borderRadius`)
2. Properties (`height: 10px;`)
3. Pseudo elements (`::before`)
4. Sub-classes (`.active`)
5. Separate classes with newlines

**Theming:**
- Global theme variables in CSS (e.g., `var(--primaryColor)`)
- Local SCSS variables for within-file use (e.g., `$borderRadius: 10px`)

### Translation Strings

**Two methods for localization:**

1. **Static** (most common): `window.static_translate`
   - Use in: Functions, message handlers, dialogs
   - Safe default choice

2. **Dynamic** (React components): `i18nContext` or `useTranslationFunction()`
   - Use in: Components that need to re-render on language change
   - Functional components: `useTranslationFunction()` hook
   - Class components: `<i18nContext.Consumer>{tx => ()}</i18nContext.Consumer>`

**Thumb rule**: When unsure, use `static_translate`.

### Console Logging

- `console.log` triggers ESLint warnings
- Prefer proper logging system (see `docs/LOGGING.md`)
- Allowed in E2E tests (`no-console: off` for test files)

## Testing Guidelines

### Unit Tests

- Location: `packages/*/src/tests/` or `packages/*/tests/`
- Framework: Mocha + Chai
- Run: `pnpm -w test`
- TypeScript tests use ts-node registration

### E2E Tests

- Location: `packages/e2e-tests/tests/`
- Framework: Playwright
- Target: Browser edition
- Run: `pnpm -w e2e` (builds browser target first)
- See `docs/E2E-TESTING.md` for details

**E2E best practices:**
- Always await `expect()` calls (enforced by `@typescript-eslint/no-floating-promises`)
- See Playwright best practices: https://playwright.dev/docs/best-practices

## Git Workflow

### Commit Message Format

Use **Conventional Commits** format for automatic changelog generation:

```
<type>[optional scope]: <description>
```

**Types:**
- `feat:` or `add:` → Appears in "Added" section
- `fix:` → Appears in "Fixed" section
- `change:` or `update:` → Appears in "Changed" section
- `remove:` → Appears in "Removed" section
- `refactor:` → "Refactor" section
- `docs:`, `test:`, `chore:`, `ci:` → Not in changelog

**Examples:**
```
feat: add support for multiple selection in chat list
fix: prevent crash when scanning invalid QR codes
change: update electron from 37.1.0 to 37.6.0
refactor: simplify message rendering logic
docs: update contributing guidelines
```

### Branching

- Feature branches: `<username>/<feature>` (e.g., `alice/dark-mode`)
- PRs merged to: `main` branch
- **Do NOT** merge `main` into feature branches
- Use `git rebase main` instead when feature diverges from main

### Merging Strategy

**Squash-merge (default):**
- UI development often has small tweak commits
- Squash multiple commits into one
- **Critical**: Ensure final commit message follows conventional commit format

**Rebase-merge (when appropriate):**
- All commits are meaningful and well-written
- Each commit follows conventional commit format
- Preserves commit history

**After approval:**
- Author merges their own PR (preferred for correct merge strategy)
- If no write access, leave note about preferred merge strategy

### Changelog

- Auto-generated from commit messages via `git-cliff`
- Configuration: `cliff.toml`
- PRs should have changelog entry (or use `#skip-changelog` with reason)
- Add `#public-preview` to PR description to publish preview builds

## Common Tasks

### Adding a New Feature

1. Read relevant existing code first
2. Make only the requested changes
3. Follow existing patterns in the codebase
4. Add tests if appropriate
5. Run `pnpm -w check` before committing
6. Write conventional commit message

### Fixing a Bug

1. Identify the bug location
2. Read surrounding code for context
3. Make minimal fix (don't refactor unnecessarily)
4. Test the fix
5. Run `pnpm -w check`
6. Commit with `fix:` prefix

### Updating Styles

1. Locate the component's style file
2. If no `styles.module.scss`, consider creating one and refactoring
3. Follow CSS guidelines (see above)
4. Use logical properties for RTL support
5. Avoid breaking existing themes
6. Run `pnpm -w fix:format` to format SCSS

### Updating Core

See `docs/UPDATE_CORE.md` for detailed instructions on updating the Delta Chat core library.

### Making a Release

See `RELEASE.md` for the complete release process.

## Important Files and Locations

### Configuration Files

- `package.json` - Root workspace configuration and scripts
- `pnpm-workspace.yaml` - Workspace package definitions
- `eslint.config.js` - ESLint configuration (flat config format)
- `.prettierrc.yml` - Prettier formatting rules
- `cliff.toml` - Changelog generation configuration
- `tsconfig.json` - TypeScript configuration (per package)

### Entry Points

- **Electron main**: `packages/target-electron/src/main/index.ts`
- **Frontend**: `packages/frontend/src/main.tsx`
- **Runtime interface**: `packages/runtime/runtime.ts`

### Key Frontend Files

- `packages/frontend/src/App.tsx` - Main app component
- `packages/frontend/src/ScreenController.tsx` - Screen routing logic
- `packages/frontend/src/backend-com.ts` - Backend communication
- `packages/frontend/src/keybindings.ts` - Keyboard shortcuts

### Documentation

- `README.md` - User-facing documentation
- `CONTRIBUTING.md` - Contribution guidelines
- `docs/DEVELOPMENT.md` - Developer setup and workflows
- `docs/STYLES.md` - CSS/SCSS conventions
- `docs/LOGGING.md` - Logging system
- `docs/E2E-TESTING.md` - E2E testing guide
- `docs/TROUBLESHOOTING.md` - Common issues for users

## Architecture Patterns

### Runtime Abstraction Layer

The project uses a **runtime abstraction pattern** to support multiple targets (Electron, Tauri, Browser):

1. **Runtime Interface**: `packages/runtime/runtime.ts`
   - Defines abstract interface for platform-specific functionality
   - Methods for: UI lifecycle, file operations, notifications, etc.

2. **Runtime Implementations**:
   - `packages/target-electron/runtime-electron/`
   - `packages/target-tauri/runtime-tauri/`
   - `packages/target-browser/runtime-browser/`

3. **Frontend Usage**:
   - Frontend code imports from `@deltachat-desktop/runtime-interface`
   - Runtime implementation injected at build time

### Component Structure

**Typical React component:**
```
components/MyComponent/
├── index.tsx              # Component implementation
├── styles.module.scss     # Component-specific styles
└── SomeSubComponent/
    ├── index.tsx
    └── styles.module.scss
```

### State Management

- React Context for global state
- Local component state with `useState`/`useReducer`
- Stores in `packages/frontend/src/stores/`

### Communication with Core

- **JSON-RPC** protocol via `@deltachat/jsonrpc-client`
- Asynchronous communication pattern
- Debug with `exp.printCallCounterResult()` in dev console

### Build System

1. **TypeScript compilation**: `tsc` for type checking, `esbuild` for bundling
2. **SCSS compilation**: `sass` compiler
3. **Static assets**: Copied via `bin/copy.js`
4. **Themes**: Generated from SCSS in `packages/frontend/themes/`

## Best Practices for AI Assistants

### Before Making Changes

1. **Read the relevant code first** - Never propose changes to unread code
2. **Check existing patterns** - Look at similar components/files
3. **Verify assumptions** - Don't assume structure without verification
4. **Review documentation** - Check docs/ for specific guidance

### When Writing Code

1. **Match existing style** - Consistency with existing code is paramount
2. **Minimal changes** - Don't refactor code you're not explicitly modifying
3. **No over-engineering** - Avoid adding unnecessary abstractions
4. **Security awareness** - Watch for XSS, SQL injection, command injection
5. **Type safety** - Use TypeScript types properly

### Code Review Checklist

- [ ] Runs `pnpm -w check` successfully
- [ ] Follows conventional commit format
- [ ] Matches existing code style
- [ ] No unnecessary changes or refactoring
- [ ] Security vulnerabilities considered
- [ ] Works with RTL languages (if UI change)
- [ ] Translation strings properly used
- [ ] Tests added/updated if appropriate

### Common Pitfalls to Avoid

1. **Don't add features beyond requirements** - Stick to what was asked
2. **Don't add comments to unchanged code** - Only comment new logic if needed
3. **Don't add error handling for impossible cases** - Trust internal code
4. **Don't create abstractions for one-time use** - YAGNI principle
5. **Don't use backwards-compatibility hacks** - Delete unused code completely
6. **Don't modify main process without knowing** - Requires full rebuild
7. **Don't break themes** - Test style changes with different themes
8. **Don't skip the file read** - Always read before editing

### Working with This Codebase

**The Delta Chat Desktop project values:**
- Simplicity over complexity
- Consistency over personal preference
- Working code over perfect code
- User needs over hypothetical features

**Respect the existing architecture:**
- Multi-target runtime abstraction
- CSS Modules for component isolation
- Conventional commits for changelog
- pnpm workspaces for monorepo

**Communication:**
- PRs should have clear descriptions
- Include screenshots for UI changes
- One logical change per PR
- Changelog entry or `#skip-changelog` with reason

---

## Quick Reference

**Start development:**
```bash
pnpm -w dev                    # Start Electron in dev mode
pnpm -w watch:electron         # Watch mode (terminal 1)
pnpm -w start:electron         # Run app (terminal 2)
```

**Check code:**
```bash
pnpm -w check                  # All checks
pnpm -w fix                    # Auto-fix issues
```

**Test:**
```bash
pnpm -w test                   # Unit tests
pnpm -w e2e                    # E2E tests
```

**Key directories:**
- Frontend code: `packages/frontend/src/`
- Components: `packages/frontend/src/components/`
- Electron main: `packages/target-electron/src/`
- Documentation: `docs/`
- Translations: `_locales/`

**Key files:**
- Workspace root: `package.json`
- ESLint config: `eslint.config.js`
- Prettier config: `.prettierrc.yml`
- Changelog config: `cliff.toml`

**Getting help:**
- Documentation: `docs/DEVELOPMENT.md`
- Contributing: `CONTRIBUTING.md`
- Issues: https://github.com/deltachat/deltachat-desktop/issues
- Forum: https://support.delta.chat

---

*This guide is maintained for AI assistants working on the Delta Chat Desktop codebase. Last updated: 2025-11-24*
