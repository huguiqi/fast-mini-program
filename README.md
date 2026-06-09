# fast-mini-program

A Claude Code skill that rapidly scaffolds WeChat mini program projects.

## Tech Stack

- **uni-app** — Cross-platform framework
- **Vue 3** — Composition API
- **Vite 5** — Build tool
- **TypeScript** — Type safety
- **UnoCSS** — Atomic CSS (PostCSS mode)
- **uview-plus** — Vue 3 component library (60+ components, auto-import via easycom)

## What It Creates

A production-ready scaffold with:

- Project initialized from `dcloudio/uni-preset-vue#vite-ts`
- All dependencies installed and configured
- HTTP request utility with token management and 401 handling
- User store (token + userInfo with localStorage persistence)
- TypeScript type definitions (PageParams, PageResult, ApiResponse, etc.)
- SCSS design tokens (colors, fonts, spacing, radius)
- Global styles (card, status tags, safe area)
- Date and format utility functions
- A single empty index page as starting point
- Build verification (`npm run build:mp-weixin`)

## Installation

```bash
# Clone this repo as a Claude Code plugin marketplace
claude plugin marketplace add huguiqi/fast-mini-program

# Or install directly
claude plugin install fast-mini-program@huguiqi/fast-mini-program
```

Or manually copy the `skills/fast-mini-program` directory to `~/.claude/skills/`:

```bash
git clone https://github.com/huguiqi/fast-mini-program.git
cp -r fast-mini-program/skills/fast-mini-program ~/.claude/skills/
```

## Usage

In any directory, type:

```
/fast-mini-program
```

You'll be asked for:
1. **Project name** — English, used as directory name (e.g., `my-shop`)
2. **Project description** — Chinese, used in package.json and CLAUDE.md (e.g., `电商微信小程序`)

The skill will then:
1. Scaffold the project with `npx degit`
2. Install all dependencies
3. Write all configuration and template files
4. Run `npm run build:mp-weixin` to verify
5. Generate a `CLAUDE.md` with project docs

## Project Structure (Generated)

```
<project-name>/
├── src/
│   ├── api/index.ts          # API layer (request wrapper)
│   ├── store/user.ts         # User state (token + userInfo)
│   ├── types/index.ts        # TypeScript definitions
│   ├── utils/
│   │   ├── request.ts        # HTTP client (auto token, 401 redirect)
│   │   ├── date.ts           # Date utilities
│   │   └── format.ts         # Number/text formatting
│   ├── styles/
│   │   ├── variables.scss    # Design tokens
│   │   └── common.scss       # Global styles
│   ├── pages/index/index.vue # Empty index page
│   ├── App.vue               # Root component
│   ├── main.ts               # Entry (registers uview-plus)
│   └── pages.json            # Routes + easycom config
├── uno.config.ts
├── postcss.config.js
├── vite.config.ts
├── tsconfig.json
└── CLAUDE.md
```

## Key Design Decisions

- **UnoCSS uses PostCSS mode** (not Vite plugin) because `unocss/vite` is ESM-only and incompatible with uni-app's Vite 5.2.8
- **uview-plus auto-imports** via easycom rules in `pages.json` — no manual imports needed
- **No business logic** — only generic scaffold code (login API as example)
- **Only one page** — `pages/index/index.vue` as empty starting point

## References Included

The skill bundles reference docs for WeChat Mini Program development:

- **Design guidelines** — Colors, fonts, navigation, buttons, spacing, loading patterns
- **Development framework** — Project structure, WXML/WXSS, lifecycle, data binding, APIs

## License

MIT
