```instructions
## Purpose

This file gives concise, actionable instructions for AI coding agents working on this repository. It highlights the generator-driven workflow, dev/test steps, project-specific conventions, and quick examples to make edits safe and reviewable.

## Big picture

- The extension replaces VS Code's Markdown preview styling with GitHub Markdown CSS themes.
- CSS is generated (authoritative) by `build/generate-github-css.mjs` and written to `dist/`. `package.json` exposes those files via `contributes.markdown.previewStyles` so the Markdown preview loads them at runtime.

## Read these files first

- `build/generate-github-css.mjs` — generator; controls `themes` array, selector rewriting, and filename mapping.
- `package.json` — `scripts.build`, `scripts.vscode:prepublish`, and `contributes.markdown.previewStyles`.
- `dist/` — generated outputs (CSS + compiled extension). Do not commit manual edits here.
- `README.md` — user-facing notes; helpful for verifying expected behavior.

## Dev quick commands

- Install deps: `npm install`
- Generate CSS outputs: `npm run build`
  - This runs `node ./build/generate-github-css.mjs` and writes `github-markdown-*.css` into `dist/`.
- Prepare for publishing (includes build): `npm run vscode:prepublish`
- Test locally: open the repo in VS Code and launch the Extension Development Host (Run Extension). After `npm run build`, reload and open a Markdown preview to confirm style changes.

## Conventions & gotchas (important)

- Never hand-edit files under `dist/`. Always change the generator or source templates and run `npm run build`.
- Scope any custom rules to `.github-markdown-body` — the generator relies on that root selector to isolate styles.
- Theme identifiers in the generator use underscores (`dark_dimmed`) but output filenames replace `_` with `-` (e.g. `github-markdown-dark-dimmed.css`).
- If you add or rename themes, update `themes` in `build/generate-github-css.mjs`, run `npm run build`, and ensure `package.json` references the exact output filenames.

## Useful code patterns and searches

- Look for `.github-markdown-body` to find where custom styles should apply.
- Search for `markdown.previewStyles` in `package.json` to see which files are injected into previews.
- Inspect `build/generate-github-css.mjs` for the selector rewriting logic (it shows how the generator adapts GitHub CSS to VS Code color modes).

## Concrete examples

- Example theme identifier -> filename: `dark_dimmed` -> `github-markdown-dark-dimmed.css`.
- Generator entry: `build/generate-github-css.mjs` contains a `themes` array — add/remove identifiers there, then run `npm run build`.

## What to do when changing styles

1. Edit `build/generate-github-css.mjs` (or the template it uses).
2. Run `npm run build` and confirm files appear in `dist/`.
3. If you changed `package.json` `contributes.markdown.previewStyles`, ensure filenames match the new outputs.
4. Launch VS Code Extension Development Host and open a Markdown preview to validate.

## Asking for clarification

If something in the codebase is unclear or you'd like additional snippets (e.g., unit-test harness, local debug tips for the generator), reply with the area you want expanded and I will update this guide.

```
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
