# Development

| Command | What it does |
| --- | --- |
| `bun run dev` | Starts the dev server at `localhost:4321` |
| `bun run build` | Builds the static site to `dist/` |
| `bun run preview` | Serves the built site at `localhost:4321` |
| `bun run check` | Type-checks the Astro and Svelte files |
| `bun run lint` | Checks formatting and lint rules; `bun run lint:fix` applies safe fixes |
| `bun test` | Runs the unit tests for the link converter |
| `bun run test:e2e` | Runs the browser tests against `dist/` |

Before the first browser test, run `bunx --bun playwright install chromium`. Run `bun run build` before each run, because the tests use the built site.

## Adding a language

1. Copy `src/i18n/locales/en.json` to `<lang>.json` in the same folder and translate it.
2. Add the language to `languages` and `translations` in `src/i18n/utils.ts`.
3. Accept its code in `decode` in `src/lib/stores/language.ts`. Otherwise the choice is lost on reload.
4. Add a menu button in `src/components/LanguageSwitcher.svelte`.
5. Add its code to `i18n.locales` in `astro.config.mjs`.
