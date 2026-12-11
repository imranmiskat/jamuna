<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## Project shape

- Single Next.js 16.4.6 App Router app in `src/app`; there is no `pages/` directory or monorepo. Imports use `@/*` -> `src/*`.
- npm only (`package-lock.json`). Node 22+ is required by the `cn` package.
- `src/components/ui` is a preinstalled shadcn registry (`components.json` style `base-nova`), not bespoke app code. Shared helpers live in `src/lib` and `src/hooks`.
- No test runner, CI, or formatter config. Verify with lint plus build/typecheck.

## Commands

```bash
npm run dev        # Turbopack dev server on http://localhost:3000
npm run build      # Turbopack production build; also runs TypeScript
npm run lint       # ESLint 9 flat config
npm run lint -- src/app/page.tsx                 # focused lint
node node_modules/typescript/bin/tsc --noEmit    # fast typecheck without building
```

- Do not add `--turbopack`: Next 16 uses Turbopack by default for dev and build.
- On Windows PowerShell, `npm`/`npx` may be blocked by execution policy; use `npm.cmd`/`npx.cmd`.

## UI conventions

- Components use Base UI (`@base-ui/react`), not Radix. Use Base UI props such as `render={<Button />}`; there is no `asChild`. Check the installed wrapper before copying shadcn/Radix examples.
- Merge classes with `cn` from `"cn"` (also re-exported by `@/lib/utils`). There is no `clsx`/`tailwind-merge` setup.
- Tailwind is v4 CSS-first: there is no `tailwind.config.*`. Theme tokens and dark mode live in `src/app/globals.css`. The `@tailwindcss/turbopack` CSS loader in `next.config.ts` is required; do not remove it.
- Add new registry components with `npx shadcn add <name>` rather than hand-writing files in `src/components/ui`.
- Icons come from `lucide-react`. Shiki highlighting is configured in `src/lib/highlighter.tsx`; add new languages to both its `languages` and `aliases` maps.

## Next 16 / Cache Components gotchas

- `next.config.ts` enables `cacheComponents`, `partialPrefetching`, and `reactCompiler`.
- With Cache Components on, route exports `dynamic`, `revalidate`, `fetchCache`, and `runtime` are unsupported. Wrap request-time data in `<Suspense>` or cache it with `use cache`; synchronous `new Date()`, `Math.random()`, or `crypto.randomUUID()` in prerendered code fails the build. Read `node_modules/next/dist/docs/01-app/02-guides/migrating-to-cache-components.md` before adding data fetching.
- `next dev` rewrites the managed block at the top of this file. Leave it in place.
- Lint baseline is not clean: `src/components/ui/carousel.tsx` and `src/hooks/use-mobile.ts` fail `react-hooks/set-state-in-effect`, and `src/app/page.tsx` has an unused `Image` warning. Build and `tsc` pass. Treat these as pre-existing, not regressions from your change.
