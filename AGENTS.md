# CRUSH.md - Codebase Reference for Agents

## Other lists

[yaal](https://github.com/0xWelt/yaal) is the index of these lists:

- [Awesome-Agent-Ecosystem](https://github.com/0xWelt/awesome-agent-ecosystem): Terminal products people open, the services agents call, the models that drive them, and the open standards they share. A tool that authors an image or video as code and then renders it belongs here, under Agent Services / Design.
- [Awesome-AI-Hardware](https://github.com/0xWelt/awesome-ai-hardware): Hardware products whose core selling point is AI or an AI agent.
- [Awesome-AIGC](https://github.com/0xWelt/awesome-aigc): Generative image and video models, and products whose core is model-generated images or video.
- [Awesome-LLM-RL](https://github.com/0xWelt/awesome-llm-rl): Open-source projects, tools, and learning resources for reinforcement learning with LLMs.

## Toolchain

This project consumes the [yaal](yaal/) submodule (Vite+ powered). Use
[Vite+](https://viteplus.dev) (`vp`) as the unified command entry point; ESLint,
Prettier, Husky, and lint-staged are no longer used.

## Build/Lint/Test Commands
**First run:** `cd yaal`

- `vp run build` - Build production bundle (auto-detects config and README)
- `vp run dev` - Development server (auto-detects config and README)
- `vp check` - Format, lint, and type-check in one pass (use `--fix` to auto-fix)
- `vp fmt` - Format only
- `vp lint` - Lint only
- `vp run parse-readme` - Parse README to generate tool data
- `vp install` - Install dependencies

## Code Style Guidelines
- **Imports**: TypeScript, no extensions, use `@/` alias for root
- **Formatting**: 2 spaces, single quotes, semicolons, trailing commas (Oxfmt)
- **Types**: Interfaces for props, strict TypeScript enabled
- **Naming**: PascalCase components, camelCase functions/variables
- **Error handling**: Try-catch with fallbacks, never throw in UI
- **Styling**: Tailwind CSS, custom classes in `globals.css`
- **Structure**: `/app` Next.js pages, `/components` React components
- **Config**: Use `lib/config.ts` for environment detection
- **Pre-commit**: `vp staged` runs automatically via `.vite-hooks/pre-commit`

## Single Test/Script Commands
- `cd yaal && vp node scripts/parse-readme.js` - Run single script
- `cd yaal && vp node scripts/generate-github-config.js` - Generate GitHub config
- Use `cd yaal && vp check` for quick quality validation

## List data

This repository is awesome-llm-rl (`https://github.com/0xWelt/awesome-llm-rl`), an English-only list. The live site is `https://0xwelt.github.io/awesome-llm-rl/`. List data lives under `contents/`. `README.md` is the English positioning page, not the entry catalog. Do not add a translated README, a `contents-es/` tree, bilingual frontmatter, or a replacement Spanish page.

Design directories from entries that exist. Do not add empty directories. Every folder has `_meta.md`: YAML `title` in the frontmatter, and the group description as the body.

Entry files use YAML frontmatter with `name` and `link`. The description is the markdown body. Cross-link a related entry with a markdown link to that entry's canonical `link`, using the entry name as the link text.

Official previews follow yaal's list data rules (`yaal/AGENTS.md`, List data sources). `image` is optional. When present, set it in the entry frontmatter as an absolute `https` URL:

```yaml
image: https://example.com/preview.png
```

Use a real official project-site preview card, or a maintainer-set repository social preview (`repository-images.githubusercontent.com`) that is not merely a logo. GitHub auto-generated Open Graph cards (`opengraph.githubassets.com` and similar) are not acceptable. Skip logos, app icons, unofficial screenshots, ads, and price-promotion cards. Do not commit image binaries.
