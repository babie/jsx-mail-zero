# jsx-mail-zero

> Zero-Dependency JSX Email Library for Edge Runtimes (~1kb)

Cloudflare Workers, Deno, Bun, Vercel Edge, any JS runtime.  
No React, no Node.js, no TailwindCSS, no heavy build pipeline.

## 🎯 Goal

Write transactional emails with JSX/TSX, compile them to **safe HTML** on the edge, and send via any email API (`fetch` only).  
The library is just **a small JSX runtime + renderer + email safety compiler**.

## 📦 Public API

```tsx
/** @jsxImportSource jsx-mail-zero */

import { Email, Section, Text, Button, Image, Spacer, renderEmail } from 'jsx-mail-zero';

type Props = { name: string };

export const WelcomeEmail = ({ name }: Props) => (
  <Email preview="Welcome to our app">
    <Section>
      <Text>Hello {name}</Text>
      <Spacer height="20px" />
      <Button href="https://example.com">Open dashboard</Button>
    </Section>
  </Email>
);
```

```ts
const html = renderEmail(<WelcomeEmail name="User" />, {
  pretty: true,
  lang: 'en',
  compat: 'strict',
});
```

## 🧱 Architecture (3 Layers)

1. **JSX Runtime**  
   Implements `jsx`, `jsxs`, `Fragment` to build a virtual node tree.  
   Output format is minimal (no hooks, no effects) and optimized for HTML string rendering.

2. **Renderer**  
   Converts virtual nodes to HTML string.  
   - `style={{ fontSize: '16px', lineHeight: '1.5' }}` → `style="..."`  
   - text escape, attributes serialization, proper nesting.

3. **Email Compiler**  
   Applies **email safety rules** to the HTML output:
   - forbid or warn on dangerous CSS (`position`, `float`, `grid`, `flex`, etc.)
   - rewrite or strip unsafe shorthand CSS
   - add Outlook/IE conditional comments if needed
   - inject `preview` text when available
   - optional minify / pretty-print

## 🧩 Core Components

Implement via TSX; all are just simple wrappers around `style` and semantic props.

- `<Email preview lang>`: root, adds DOCTYPE, meta, lang, body wrapper.
- `<Section>`: table-based section (`role="presentation"`).
- `<Row>`: `<tr>`.
- `<Column>`: `<td>` with safe padding and alignment.
- `<Text>`: `<div>` with readable font-size, line-height, line-height, etc.
- `<Button href>`: `<a>` with safe inline styles, no `:hover` or animations.
- `<Image alt width height>`: `<img>` with mandatory `alt`, width, height.
- `<Spacer height width>`: invisible div/space helper.

Use props only for **variants**, not for arbitrary CSS:

```tsx
<Button tone="primary" size="md" href="https://example.com">
  Click me
</Button>
```

## 🚫 Email Safety Rules

These rules are **enforced at runtime/cooktime**, not just docs.  
When unsafe patterns are detected, the library can either strip them or throw/warn (dev vs prod option).

- **forbid** (or strip, with warning):
  - `position`, `float`, `display: grid|flex`, `transform`, `transition`, `animation`, `box-shadow`
  - `margin` shorthand, prefer `marginTop`, `marginRight`, etc.
  - `font-family` with web-only fonts (require you to define fallbacks)
- table attributes:
  - add `role="presentation"` to layout tables automatically
  - add `cellpadding="0"` and `cellspacing="0"`
- images: require `alt`, `width`, `height`; warn on missing
- `class`:
  - forbid raw `className` for email layout
  - allow only via **component variants** (`<Text variant="warning" />`), turned into safe inline styles

These rules can be toggled by `compat` modes:

- `"strict"`: aggressive stripping, maximum compatibility.
- `"loose"`: just warnings, minimal stripping.

## 🧰 Styling Strategy (No Tailwind)

No Tailwind, no CSS-in-JS, no PostCSS.  
Only **`style` prop as object** and **component variants**.

- base: `style={{ fontSize: '16px', lineHeight: '24px' }}`.
- variants: `<Button tone="primary">` → built-in combinations of `bg`, `color`, `border`, `padding`.

High-level idea: treat JSX as a **typed email template engine**, not as a general UI framework.

## 🌐 Runtime Requirements

- **Cloudflare Workers / any JS edge runtime**
- The library:
  - does not import `react`
  - does not import `node:` modules
  - does not require bundler to run (but may use TS compiler)
  - works as ES module: `import { renderEmail } from 'jsx-mail-zero';`

Building your own email HTML string from JSX feels like using `ReactDOM` or `@jsx-email/core`,  
but **only for one thing: email HTML**.

## 💡 Design Principles

- **Zero deps**: only TypeScript compiler/runtime. No React, no Node.js APIs, no CSS frameworks.
- **Size**: ~1kb (min+gzip). Focus on the core: `jsx runtime + renderer + compiler`.
- **Worker/edge-first**: no file I/O, no `fs`, no `process` — just `fetch`-style usage.
- **Email-first**: the API gently pushes you toward email-safe patterns (tables, inline styles, strict layout).
- **Type-safe**: full TSX support, strong typing for props, no `any`.

## 📁 File Structure (Chicago-style / 1-package design)

```text
jsx-mail-zero/
├── src/
│   ├── jsx-runtime.ts
│   ├── render-to-string.ts
│   ├── email-compiler.ts
│   ├── types.ts
│   └── components/
│       ├── index.ts
│       ├── Email.tsx
│       ├── Section.tsx
│       ├── Text.tsx
│       ├── Button.tsx
│       ├── Image.tsx
│       └── Spacer.tsx
├── examples/
│   └── welcome.tsx
├── README.md
└── package.json
```

No tests yet; tests are optional for v0.1.

## 🚀 Usage Example (Edge-Style)

```tsx
// in your CF Worker / edge handler

import { renderEmail } from 'jsx-mail-zero';
import { WelcomeEmail } from './emails/WelcomeEmail';

async function handleEmailRequest() {
  const name = 'User';
  const html = renderEmail(<WelcomeEmail name={name} />);

  // send via any API
  const res = await fetch('https://api.resend.com/emails', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${RESEND_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      from: 'app@example.com',
      to: 'user@example.com',
      subject: 'Welcome',
      html,
    }),
  });

  if (!res.ok) {
    throw new Error('Failed to send email');
  }

  return new Response('OK');
}
```

## 📈 Future Extensions

- `renderText()` for plain-text version.
- some `Outlook` helper for conditional comments.
- embed images as `` URLs (optional).
- theme system: dark/light color sets.
- typing utilities for `Email` variant.  

But even `v0.1` is **the smallest jsx-mail-zero possible**: jsx runtime + renderer + safety compiler.
