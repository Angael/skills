---
name: chrome-extension
description: Use when building, rewriting or reviewing private Chrome/Chromium extensions.
---

- Target Chrome/Chromium MV3 only. Use pnpm, WXT, strict TypeScript and the latest stable SolidJS for UI.
- Build directly into the visible `dist/` directory so Chrome can load `dist/manifest.json` without a nested browser folder.
- Bundle everything locally. Keep permissions minimal and personal configuration out of the bundle.
- Use dark themes only. Pick styling per project, defaulting to CSS Modules. Prefer live saving with visible errors.
- Keep browser calls separate from pure logic. Preserve saved settings through upgrades. Keep the structure proportional to the project.
- Cover important logic with Vitest. Skip E2E and Playwright.
- Keep scripts minimal. Run `pnpm check:fix` after changes (Oxfmt write, Oxlint fix, typecheck, tests, build). Provide dev and ZIP commands.
- Use private GitHub repositories when publishing is requested.
