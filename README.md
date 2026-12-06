# modern-css-svelte

Agent skill with opinionated rules for modern CSS in Svelte projects. Derived from [moderncss/skills](https://github.com/moderncss/skills) and adapted to Svelte's scoped component styles, cascade order and build output (sibling of [modern-css-astro](https://github.com/gustavomunix/modern-css-astro)).

## Install

Use the package manager of your project:

```bash
npx skills add gustavomunix/modern-css-svelte
pnpm dlx skills add gustavomunix/modern-css-svelte
bunx skills add gustavomunix/modern-css-svelte
```

The skill depends on `modern-web-guidance`:

```bash
npx skills add https://github.com/googlechrome/modern-web-guidance --skill modern-web-guidance
```

The CLI installs into `.agents/skills/` and records a hash in `skills-lock.json`. Run `skills update` to pull new versions.

To copy by hand, put this folder in a project's `.agents/skills/` or in `~/.agents/skills/`.

## Contents

- `SKILL.md`: the rules and how to apply them.
- `references/svelte-styling.md`: scoping by the Svelte compiler, `:global()`, global styles and cascade order in Svelte.

## Companion lint

Pair with [`stylelint-config-modern-astro`](https://github.com/gustavomunix/stylelint-config-modern-astro) (v0.2+), which covers `.astro` and `.svelte` `<style>` blocks via `postcss-html` on top of `stylelint-config-modern`.
