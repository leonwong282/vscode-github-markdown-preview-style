## What this repo is

This VS Code extension replaces the built-in Markdown preview styling with GitHub's Markdown CSS themes. The repo generates theme-aware CSS files into `dist/` and exposes them via the `markdown.previewStyles` contribution in `package.json`.

## Quick dev workflow (commands you can run)

- Install dependencies: `npm install`
- Build the generated CSS files: `npm run build`
  - This runs `node ./build/generate-github-css.mjs` and writes multiple `github-markdown-*.css` files into `dist/`.
- Prepare for publishing: `npm run vscode:prepublish` (runs `npm run build`).

When testing locally, open the extension in VS Code (Run Extension) or reload the window after `npm run build`, then open a Markdown preview to see the styles applied.

## Important files and patterns to know

- `build/generate-github-css.mjs` — central script that uses the `generate-github-markdown-css` package to produce theme CSS. It:
  - Writes base styles (root selector `.github-markdown-body`) and theme-variable files.
  - Contains the `themes` array; add/remove theme names here to change generated outputs.
  - Rewrites selectors to support the extension's color-mode logic (`[data-color-mode]`, `.vscode-body.vscode-light`, etc.).
- `package.json` — key metadata:
  - `scripts.build` -> `node ./build/generate-github-css.mjs` (run to regenerate CSS)
  - `contributes.markdown.previewStyles` -> lists the generated CSS files that the extension injects into the Markdown preview
  - `main` / `browser` point to `dist/extension.js` (the compiled extension entry)
- `dist/` — generated assets (CSS and the compiled extension). The repo does not commit `dist/` sources here; they are produced by the build script.

## Project-specific conventions

- CSS generation is authoritative: do not hand-edit `dist/*.css` — run `npm run build` to regenerate.
- When adding custom styles intended to be user-configurable, target the `.github-markdown-body` selector (this is how the generator scopes styles).
- Theme naming: `generate-github-css.mjs` uses theme identifiers like `light`, `dark_dimmed`, `light_colorblind`. The file maps `_` to `-` when saving filenames (e.g. `dark_dimmed` -> `github-markdown-dark-dimmed.css`).

## How an AI coding agent should approach changes

- Prefer editing the generator (`build/generate-github-css.mjs`) or source templates rather than `dist/` files.
- When adding/removing themes, update the `themes` array in `build/generate-github-css.mjs` and run `npm run build` to validate output names referenced in `package.json`.
- If you touch `package.json` `contributes.markdown.previewStyles`, ensure each referenced filename exists under `dist/` after running the build script.
- Keep changes minimal and verify by opening a Markdown preview in VS Code (the preview loads the CSS from the extension's `dist/` assets).

## Files to check for context/examples

- `README.md` — usage and configuration notes for users
- `build/generate-github-css.mjs` — how CSS is generated and how selectors are transformed for VS Code
- `package.json` — where generated CSS is registered and what scripts run the build

If any of these points are unclear or you want the instructions tailored (for example, adding how to run tests or bundling the extension), tell me what to expand and I will update this file.
