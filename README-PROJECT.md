# Text Behind Image — Free AI Photo Editor

Place stylish text **behind** any person or object in your photo. The AI runs
100% in your browser, so your photos never leave your device.

## Quick Start (Local Development)

```bash
# 1. Install dependencies
npm install

# 2. Run the dev server
npm run dev

# 3. Open http://localhost:3000
```

## Deploy for Free on Vercel

See **HOW-TO-LAUNCH-FOR-FREE.md** for the full baby-steps guide (GitHub + Vercel, ~15 min, $0).

### Quick Vercel Checklist

1. Upload these files to a GitHub repo (the repo ROOT must contain `package.json`, `src/`, `next.config.ts`)
2. Go to vercel.com → New Project → Import your repo
3. Framework Preset: **Next.js** (auto-detected)
4. Build Command: `next build` (leave as default — don't override)
5. Output Directory: `.next` (leave as default)
6. Install Command: `npm install` (leave as default)
7. Environment Variables: add `DATABASE_URL` = `file:./db/custom.db`
8. Click Deploy

## Tech Stack

- Next.js 16 (App Router) + TypeScript
- Tailwind CSS 4 + shadcn/ui
- `@imgly/background-removal` (in-browser WASM, ONNX model)
- Framer Motion

## Credits

Inspired by [RexanWONG/text-behind-image](https://github.com/RexanWONG/text-behind-image).
