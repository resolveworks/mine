# mine

mine is a `web_fetch` package for [pi](https://github.com/earendil-works/pi) and Key. It connects to an externally managed Pravda browser to render pages, then returns clean markdown via Defuddle. See the README for setup and usage.

`core.ts` is the host-agnostic fetch library (`fetchMarkdown`). `index.ts` adapts it to Pi and keeps Pi's truncation, spill files, and rendering. `key.ts` is the durable Key extension, exporting `Fetch` and relying on durable output bounds. `tsconfig.build.json` emits the compiled JS and declarations under `dist/`, which the package exports and Pi manifest load.

## Development

Requires Node.js 22.18 or newer and pnpm 11.3.0.

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm typecheck
pnpm format:check
```

Use `pnpm format` to apply formatting. Run the build, typecheck, and formatting check before finishing a change; the pre-commit hook enforces typecheck and formatting. `pnpm build` regenerates the committed `dist/` artifacts.

## Version pinning

Keep mine's `playwright-core` dependency on the same `major.minor` as the Pravda browser's patchright server.

## Rendering

Tool results render as markdown with a collapsed 10-line preview; `ctrl+o` expands. Long output is truncated for the model (`truncateHead` limits) with the full content saved to a temp file, shown as a warning line. Keep this presentation consistent with scry, fork, and trace.
