# Third-party notices

SongCraft AI is released under the MIT License (see [LICENSE](LICENSE)). It
includes or is derived from the third-party material listed below, each used
under its own license. Packages installed from npm (Next.js, React, Radix UI,
lucide-react, react-icons, Auth.js, Prisma, etc.) are not copied into this
repository; each one ships its own license file in `node_modules`.

## shadcn/ui

- Source: https://github.com/shadcn-ui/ui (https://ui.shadcn.com)
- License: MIT
- Used in:
  - `src/components/ui/*.tsx` (badge, button, card, dropdown-menu, input,
    label, progress, select, separator, slider, sonner, switch, tabs),
    generated with the shadcn CLI and lightly modified;
  - the `cn()` helper in `src/lib/utils.ts`;
  - the theme tokens and base styles in `src/app/globals.css`;
  - `components.json`.

```text
MIT License

Copyright (c) 2023 shadcn

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## create-next-app template

- Source: https://github.com/vercel/next.js (`packages/create-next-app`)
- License: MIT, Copyright (c) 2025 Vercel, Inc.
- Used in: the initial project scaffold (`next.config.ts`, `tsconfig.json`,
  `postcss.config.mjs`, `eslint.config.mjs` and the root layout in
  `src/app/layout.tsx`), since modified. The template's favicon and images are
  not included.

The MIT license text is the same as above, with the copyright line
"Copyright (c) 2025 Vercel, Inc.".

## Geist and Geist Mono fonts

- Source: https://github.com/vercel/geist-font
- License: SIL Open Font License 1.1 (https://openfontlicense.org)
- Copyright 2024 The Geist Project Authors
- Used in: `src/app/layout.tsx` through `next/font/google`. The font files are
  not stored in this repository; Next.js downloads them at build time.

## YIN pitch detection

`src/lib/audio/pitch.ts` is an original implementation of the algorithm
described in A. de Cheveigné and H. Kawahara, "YIN, a fundamental frequency
estimator for speech and music", J. Acoust. Soc. Am. 111(4), 2002. No code was
copied from other implementations.
