# Project rules

## Layout and library contract

- `@dashbrains/halo` is a TypeScript React UI library using `@mui/material` v5, Emotion, and `@tabler/icons-react`, published to npm.
- For new components, follow `src/components/<Name>/` with `<Name>.tsx`, `<Name>.stories.tsx`, and `index.ts` (existing folders vary, for example `MenuItem` has no story and `Tabs` uses `Tab.stories.tsx`). Re-export public APIs from `src/index.ts`.
- `pnpm run build` emits `dist/index.js` and `dist/index.d.ts` via `tsup.config.ts`. Check `tsup.config.ts` for entry selection, and keep `*.stories.tsx` excluded in `tsconfig.json`.
- Keep `package.json` peer dependencies (`react`, `react-dom`, `@mui/material`, `@fontsource/inter`, `@tabler/icons-react`).

## Toolchain and commands

- Use pnpm 7 (7.33.7 matches `pnpm-lock.yaml` format 5.4; `.npmrc` sets `node-linker=hoisted`) and Node `v16.14.2` (`.nvmrc`; CI uses Node `16`).
- Run `pnpm install --frozen-lockfile` with pnpm 7.
- Scripts: `pnpm run lint`, `pnpm run format`, `pnpm run build-tsc`, `pnpm run build`, `pnpm run storybook` (port 6006), `pnpm run build-storybook`.
- CI in `.github/workflows/format_lint.yml` (`format`, `lint`, `tsc`) is currently blocked at install because it installs latest pnpm (12.x), which rejects lockfile 5.4.

## Commits and releases

- Follow `.commitlintrc.json` types: `ci`, `chore`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `version`.
- Husky pre-commit runs `pnpm run lint:fix` and `pnpm run format:fix`. `.husky/commit-msg` runs `yarn commitlint --edit $1` and needs `yarn` on `PATH`.
- `.github/workflows/publish.yml` runs `format_lint.yml`, `pnpm build`, and `pnpm publish --no-git-checks --access public` on GitHub releases.
