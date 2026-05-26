# Copilot Instructions

## Repository Structure

This is a collection of four independent Next.js reference/template projects, each demonstrating a specific integration pattern:

- `Common-Util-Functions/` — reusable utility function patterns
- `Firebase-Push-Notifications/` — Firebase Cloud Messaging push notification setup
- `Social-SignIn-Using-Firebase/` — Firebase OAuth social sign-in (Google, etc.)
- `SocketIO-Integration/` — real-time communication with Socket.IO

Each sub-project is fully self-contained with its own `package.json`, `node_modules`, and Next.js config. **Changes to one project do not affect the others.**

## Stack (all four projects)

- **Next.js 16.2.6** — App Router only (`src/app/`). No Pages Router.
- **React 19.2.4**
- **TypeScript 5**
- **Tailwind CSS 4** — significant breaking changes from v3; utility class names and config format differ
- **React Compiler** enabled (`reactCompiler: true` in `next.config.ts`) — do **not** manually add `useMemo`, `useCallback`, or `React.memo`; the compiler handles memoization automatically

## ⚠️ Next.js Version Warning

From `AGENTS.md` in every sub-project:

> **This is NOT the Next.js you know.** This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.

Next.js 16 introduces changes to routing, data fetching, and server/client component APIs. Always check `node_modules/next/dist/docs/` in the relevant sub-project before writing or modifying Next.js-specific code.

## Commands

Run all commands from inside a sub-project directory (e.g., `cd Firebase-Push-Notifications`):

```bash
npm run dev      # Start dev server at http://localhost:3000
npm run build    # Production build
npm run start    # Start production server (after build)
```

No test runner is configured in any sub-project.

## Conventions

- All pages use the **App Router** layout: `src/app/layout.tsx` wraps `src/app/page.tsx`
- Fonts are loaded via `next/font/google` (Geist Sans + Geist Mono) in `layout.tsx`, exposed as CSS variables (`--font-geist-sans`, `--font-geist-mono`)
- Styling uses **Tailwind CSS 4** utility classes directly in JSX — no separate CSS modules
- The root `<html>` element carries font variable classes and `antialiased`; `<body>` uses `min-h-full flex flex-col` for full-height flex layouts
- Dark mode is supported via Tailwind's `dark:` variant; components use `dark:bg-black` / `dark:text-zinc-50` patterns
