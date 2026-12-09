# Project rules

## Layout and library contract

- `@dashbrains/halo` is a TypeScript React UI component library built on `@mui/material` v5, Emotion, and `@tabler/icons-react`, published to `https://registry.npmjs.org`.
- Each component lives under `src/components/<Name>/` with `<Name>.tsx`, `<Name>.stories.tsx`, and `index.ts`. Export public components and theme helpers from `src/index.ts`.
- `tsup.config.ts` bundles non-story files from `src/` into `dist/` with `.d.ts` declarations (`dist/index.js` and `dist/index.d.ts`). Keep `*.stories.tsx` excluded from production builds and `tsconfig.json`.
- Preserve peer dependency compatibility declared in `package.json`: `react` and `react-dom` `^17.0.0 || ^18.0.0`, `@mui/material` `^5.0.0`, `@fontsource/inter`, and `@tabler/icons-react`.

## Toolchain and commands

- Use `pnpm` (`pnpm-lock.yaml` and `.npmrc` with `node-linker=hoisted`) and Node.js `v16.14.2` (`.nvmrc`; CI runs Node `16`).
- Install dependencies with `pnpm install --frozen-lockfile`.
- Run targeted checks locally, and let CI run the full suite: `pnpm run lint`, `pnpm run format`, `pnpm run build-tsc`, `pnpm run build`, and `pnpm run storybook` (port 6006) or `pnpm run build-storybook`.
- CI in `.github/workflows/format_lint.yml` runs `pnpm run format`, `pnpm run lint`, and `pnpm run build-tsc` on pull requests.

## Commits and releases

- Follow `.commitlintrc.json` for commit subjects. Allowed commit types: `ci`, `chore`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `version`.
- Husky pre-commit runs `pnpm run lint:fix` and `pnpm run format:fix`. Note that `.husky/commit-msg` invokes `yarn commitlint --edit $1`.
- `.github/workflows/publish.yml` runs `format_lint.yml`, `pnpm build`, and `pnpm publish --no-git-checks --access public` when a GitHub release is created.
