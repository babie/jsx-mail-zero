# zero-mail Monorepo Design

> Zero-dependency JSX email tooling for web-standard runtimes.

`zero-mail` is the user-facing package. It provides a small, ergonomic entrypoint for rendering HTML emails with JSX, while optional integrations live in sibling packages and remain opt-in.

## Packages

```text
packages/
  zero-mail/
  core/
  tailwindcss/
  style-directory/
```

### Package roles

#### `packages/zero-mail`

Public facade package.

- Package name: `zero-mail`
- Purpose: main entrypoint for users
- Re-exports the stable public API from `@zero-mail/core`
- Exposes optional subpath entrypoints for ecosystem adapters

Expected imports:

```ts
import { renderEmail, Email, Section, Text, Button } from 'zero-mail';
import { createTailwindThemeAdapter } from 'zero-mail/tailwindcss';
import { createStyleDirectoryThemeAdapter } from 'zero-mail/style-directory';
```

#### `packages/core`

Core rendering engine.

- Package name: `@zero-mail/core`
- Zero dependency
- Provides JSX runtime, renderer, compiler, and primitive email components
- No Node.js APIs
- No React
- No Tailwind CSS

Core responsibilities:

- JSX runtime: `jsx`, `jsxs`, `Fragment`
- Virtual node tree
- HTML string rendering
- Email-safe compiler rules
- Primitive components: `Email`, `Section`, `Row`, `Column`, `Text`, `Button`, `Image`, `Spacer`
- Optional text rendering later: `renderText()`

#### `packages/tailwindcss`

Optional Tailwind CSS adapter package.

- Package name: `@zero-mail/tailwindcss`
- Optional dependency layer
- Primary goal: read Tailwind theme values as design tokens
- Does **not** need full Tailwind utility-class support in the first version

Primary responsibilities:

- Read Tailwind theme values
- Resolve color palettes, spacing, radius, font sizes, and possibly font families
- Convert Tailwind tokens into `zero-mail` semantic email tokens
- Provide helper APIs for generating a theme object consumable by `@zero-mail/core`

Example:

```ts
import { createTailwindThemeAdapter } from 'zero-mail/tailwindcss';
import twConfig from '../tailwind.config';

const theme = createTailwindThemeAdapter(twConfig);
```

#### `packages/style-directory`

Optional Style Directory adapter package.

- Package name: `@zero-mail/style-directory`
- Optional dependency layer
- Primary goal: read Style Directory outputs or token structures and map them into `zero-mail` theme tokens

Primary responsibilities:

- Read Style Directory token JSON or similar structured token output
- Convert tokens into semantic email theme values
- Normalize token names and resolve aliases where appropriate
- Provide a stable adapter interface parallel to the Tailwind adapter

Example:

```ts
import { createStyleDirectoryThemeAdapter } from 'zero-mail/style-directory';
import tokens from '../tokens/email.json';

const theme = createStyleDirectoryThemeAdapter(tokens);
```

## Design goals

### 1. Keep core small
`@zero-mail/core` should remain the smallest possible package.

- Zero dependency
- ESM-first
- No build-time dependency on CSS frameworks
- Works on Cloudflare Workers, Deno, Bun, Vercel Edge, and browser-like runtimes

### 2. Keep adapters optional
Tailwind CSS and Style Directory support should never bloat the base package.

Users who only need JSX-to-email rendering should install:

```sh
npm install zero-mail
```

Users who need token adapters can add them explicitly:

```sh
npm install zero-mail @zero-mail/tailwindcss
npm install zero-mail @zero-mail/style-directory
```

### 3. Preserve tree-shaking
The package architecture should allow bundlers to exclude unused code.

This means:

- ESM exports
- named exports
- `sideEffects: false`
- no top-level eager imports of optional adapters in the root entrypoint
- optional features exposed via subpath exports

## Recommended public API design

### `zero-mail`

The main package should expose only core features at the root path.

```ts
import { renderEmail, Email, Text, Button } from 'zero-mail';
```

### `zero-mail/tailwindcss`

Optional adapter entrypoint.

```ts
import { createTailwindThemeAdapter } from 'zero-mail/tailwindcss';
```

### `zero-mail/style-directory`

Optional adapter entrypoint.

```ts
import { createStyleDirectoryThemeAdapter } from 'zero-mail/style-directory';
```

This keeps the user experience simple while preserving bundle efficiency.

## Why subpath exports instead of re-exporting everything from `zero-mail`

This is good:

```ts
import { renderEmail } from 'zero-mail';
import { createTailwindThemeAdapter } from 'zero-mail/tailwindcss';
```

This is not ideal:

```ts
import { renderEmail, createTailwindThemeAdapter } from 'zero-mail';
```

Reason:

If `zero-mail` re-exports every optional package from its top-level entrypoint, bundlers may need to touch those modules, which can weaken tree-shaking and increase bundle size. Subpath entrypoints are a cleaner separation.

## Suggested `exports` design for `packages/zero-mail/package.json`

```json
{
  "name": "zero-mail",
  "type": "module",
  "sideEffects": false,
  "exports": {
    ".": "./dist/index.js",
    "./tailwindcss": "./dist/tailwindcss.js",
    "./style-directory": "./dist/style-directory.js"
  }
}
```

### Implementation idea

`packages/zero-mail/src/index.ts`

```ts
export {
  renderEmail,
  renderText,
  Email,
  Section,
  Row,
  Column,
  Text,
  Button,
  Image,
  Spacer,
} from '@zero-mail/core';
```

`packages/zero-mail/src/tailwindcss.ts`

```ts
export { createTailwindThemeAdapter } from '@zero-mail/tailwindcss';
```

`packages/zero-mail/src/style-directory.ts`

```ts
export { createStyleDirectoryThemeAdapter } from '@zero-mail/style-directory';
```

## Theme strategy

The main theme strategy is **design-token ingestion**, not full CSS framework emulation.

### Tailwind CSS

The Tailwind adapter should focus on:

- colors
- spacing
- border radius
- font size
- font family

It should convert those values into semantic tokens such as:

```ts
{
  colors: {
    text: '#111827',
    mutedText: '#6b7280',
    background: '#ffffff',
    surface: '#f9fafb',
    primary: '#2563eb',
    primaryText: '#ffffff',
    border: '#d1d5db'
  },
  spacing: {
    xs: '4px',
    sm: '8px',
    md: '16px',
    lg: '24px'
  }
}
```

### Style Directory

The Style Directory adapter should do the same semantic mapping, but starting from design token JSON or generated token files.

The adapters should converge on the same internal output shape so that `@zero-mail/core` can remain completely adapter-agnostic.

## Recommended internal contract

Both adapter packages should output the same `ZeroMailTheme` type.

```ts
export interface ZeroMailTheme {
  colors?: {
    text?: string;
    mutedText?: string;
    background?: string;
    surface?: string;
    primary?: string;
    primaryText?: string;
    border?: string;
  };
  spacing?: Record<string, string>;
  radius?: Record<string, string>;
  fontSize?: Record<string, string>;
  fontFamily?: Record<string, string | string[]>;
}
```

## Core example

```tsx
/** @jsxImportSource zero-mail */

import { Email, Section, Text, Button, renderEmail } from 'zero-mail';
import { createTailwindThemeAdapter } from 'zero-mail/tailwindcss';

const theme = createTailwindThemeAdapter({
  theme: {
    extend: {
      colors: {
        brand: {
          500: '#2563eb'
        }
      }
    }
  }
});

const WelcomeEmail = ({ name }: { name: string }) => (
  <Email theme={theme} preview="Welcome to zero-mail">
    <Section>
      <Text>Hello {name}</Text>
      <Button tone="primary" href="https://example.com">
        Open dashboard
      </Button>
    </Section>
  </Email>
);

const html = renderEmail(<WelcomeEmail name="Babie" />);
```

## Long-term ecosystem direction

Possible future adapters:

```text
@zero-mail/tailwindcss
@zero-mail/style-directory
@zero-mail/figma-tokens
@zero-mail/themes
```

This naming model scales well because:

- `zero-mail` is the product
- `@zero-mail/*` are official ecosystem packages
- all adapters stay optional
- the root package remains small and approachable

## Recommendation

Use this monorepo structure:

```text
packages/
  zero-mail/
  core/
  tailwindcss/
  style-directory/
```

Use these package names:

- `zero-mail`
- `@zero-mail/core`
- `@zero-mail/tailwindcss`
- `@zero-mail/style-directory`

Use this import style:

```ts
import { renderEmail } from 'zero-mail';
import { createTailwindThemeAdapter } from 'zero-mail/tailwindcss';
import { createStyleDirectoryThemeAdapter } from 'zero-mail/style-directory';
```

This gives you:

- a clean public brand
- optional ecosystem packages
- strong tree-shaking behavior
- a small base package
- room to grow into a broader token-adapter ecosystem


情報源

