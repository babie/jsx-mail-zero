# zero-mail 📧

> Zero-dependency JSX email rendering for any JS runtime  
> Works on **Cloudflare Workers, Deno, Bun, Vercel Edge, and Node.js-free** environments.

`zero-mail` lets you write **transactional emails in JSX** 🎨 and turn them into **safe HTML** ✅ via `renderEmail`.  
It focuses on **email-safe patterns** (tables, inline styles, no unsafe CSS) and keeps the core **small and dependency-free** 📦.

[![npm][badge-npm]][link-npm]

[badge-npm]: https://img.shields.io/npm/v/zero-mail?style=flat-square
[link-npm]: https://www.npmjs.com/package/zero-mail

## Install ⚙️

```sh
npm install zero-mail
```

If you want optional token adapters (Tailwind CSS / Style Dictionary) 🎯:

```sh
npm install @zero-mail/tailwindcss
npm install @zero-mail/style-directory
```

## Basic usage ✉️

Write emails in JSX, then call `renderEmail` to get an HTML string you can send via any API 📲.

```tsx
/** @jsxImportSource zero-mail */

import { Email, Section, Text, Button, renderEmail } from 'zero-mail';

const WelcomeEmail = ({ name }: { name: string }) => (
  <Email preview="Welcome to zero-mail 👋">
    <Section>
      <Text>Hello {name}! 🌟</Text>
      <Button href="https://example.com">Open dashboard 🚀</Button>
    </Section>
  </Email>
);

// => '<!DOCTYPE html><html>...'
const html = renderEmail(<WelcomeEmail name="Babie" />);
```

You can send it with any email provider that accepts HTML strings 📬.

```ts
const res = await fetch('https://api.resend.com/emails', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${RESEND_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    from: 'app@example.com',
    to: 'user@example.com',
    subject: 'Welcome 👋',
    html,
  }),
});
```

## Core API 💡

```ts
import {
  renderEmail,
  renderText,
  Email,
  Section,
  Text,
  Button,
  Image,
  Spacer,
} from 'zero-mail';
```

- `renderEmail(jsxNode, options?)`  
  Renders JSX trees to HTML strings, with email-safe compiler rules ⚙️.

- `renderText(jsxNode)` (optional)  
  Generates a **plain text version** of the email for fallback clients 📜.

- primitive components  
  `Email`, `Section`, `Text`, `Button`, `Image`, `Spacer`, and more 🧩.

Design principles:

- Zero dependency 🌱
- ESM-first ♻️
- Works on edge runtimes (no Node.js APIs) 🌐
- JSX only for email HTML, not full UI 📱

## Optional adapters 🧩

`zero-mail` is built to work with your existing **design-token systems** 🎨.

### Tailwind CSS adapter 🎨

Reads Tailwind theme palettes and exposes them as semantic tokens 🔤.

```ts
import { createTailwindThemeAdapter } from 'zero-mail/tailwindcss';
import twConfig from '../tailwind.config';

const theme = createTailwindThemeAdapter(twConfig);

const WelcomeEmail = ({ name }: { name: string }) => (
  <Email theme={theme} preview="Welcome to zero-mail 🌈">
    <Section>
      <Button tone="primary" href="https://example.com">
        Open dashboard 🚀
      </Button>
    </Section>
  </Email>
);
```

Purpose:

- Consume `colors`, `spacing`, `borderRadius`, `fontSize` from Tailwind 🎨
- Generate semantic theme objects (`primary`, `text`, `background`, `surface`, etc.)

### Style Dictionary adapter 🎯

Reads Style Dictionary token outputs and maps them to email theme tokens 🔢.

```ts
import { createStyleDirectoryThemeAdapter } from 'zero-mail/style-directory';
import tokens from '../tokens/email.json';

const theme = createStyleDirectoryThemeAdapter(tokens);
```

Purpose:

- Plug into existing Style Dictionary workflows 🔄
- Normalize and semantic‑label token values for emails 📊

Both adapters:

- are optional 🔀
- do not belong in the base `zero-mail` bundle 📦
- produce the same `ZeroMailTheme` shape 🧩

## Why this structure? 🤔

- `zero-mail` is the **public package** and entrypoint 🏁.
- Implementations live in `@zero-mail/core`, `@zero-mail/tailwindcss`, `@zero-mail/style-directory` 🧱.
- You only install what you need, and bundlers can **tree-shake unused adapters** 🌳.

Recommended install per use case 🛠️:

- JSX-only email rendering:
  ```sh
  npm install zero-mail
  ```
- With Tailwind tokens:
  ```sh
  npm install zero-mail @zero-mail/tailwindcss
  ```
- With Style Dictionary tokens:
  ```sh
  npm install zero-mail @zero-mail/style-directory
  ```

## See also 📚

- `DESIGN.md` – architecture and token-integration strategy 🧩
- `@zero-mail/core` – detailed design of the JSX runtime and compiler 🧠
- `@zero-mail/tailwindcss` – Tailwind theme adapter README 🎨
- `@zero-mail/style-directory` – Style Dictionary adapter README 🎯

---

`zero-mail` aims to be the **smallest, most portable JSX email engine** you can drop into any JS runtime 🌐.  
If you want to contribute, please open an issue or PR 💬.
