# RSA Webapp (`newrsa/rsa-webapp`)

Primary RightStep Ahead Next.js web application (`Next.js 16`, `React 19`, `Tailwind CSS 4`, `TypeScript`).

## Structure

- `app/page.tsx` & `app/layout.tsx`: App Router entrypoints and global layout (`globals.css`)
- `app/component/home/`: Landing and home experience components
- `app/component/navigation/`: Navigation components
- `app/component/student/`: Student-facing experience components

## Local Development

```bash
npm install
npm run dev
```

Available scripts in `package.json`:

- `npm run dev` — Start local Next.js dev server (`http://localhost:3000`)
- `npm run build` — Build production bundle
- `npm run start` — Serve production build
- `npm run lint` — Run ESLint (`eslint-config-next`)
