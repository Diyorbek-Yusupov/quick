# CLAUDE.md - Project Guide for Quick

## Overview

Next.js 14 TypeScript application (App Router, React Server Components) — a property/real estate platform backed by `api.uzmart.org` with multi-language support (Uzbek/English) and RTL awareness.

## Tech Stack

- **Framework**: Next.js 14.2 with App Router
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS + shadcn/ui (Radix UI primitives), dark mode via `next-themes`
- **State**: Zustand (user auth, localStorage-persisted) + TanStack React Query (server state, 60s staleTime)
- **Auth**: Firebase 11 (Google/Facebook/Apple OAuth + phone OTP) + custom backend token in cookies
- **i18n**: `react-intl` + `next-i18n-router`, translations fetched from API, RTL via `backward` flag
- **HTTP**: xior with request/response interceptors (auth token injection, 401 auto-logout)
- **Forms**: React Hook Form + Zod validation
- **Notifications**: Sonner (toast)

## Commands

- `npm run dev` — start dev server
- `npm run build` — production build
- `npm run lint` — ESLint

## Project Structure

```
app/[locale]/           Locale-based dynamic routing
  (auth)/               Login & multi-step sign-up pages
  (with-footer)/        Public pages with footer (home)
  layout.tsx            Root layout (providers, header, toaster)
app/providers/          ThemeProvider, QueryProvider, ServerIntlProvider
components/ui/          shadcn/ui components (button, form, input, input-otp, etc.)
components/             Header, Footer, ProfileMenu, SocialLogin, Translation
services/               API service layers (auth.ts, language.ts)
hooks/                  useAuth (Firebase social/phone auth), useTimer (OTP countdown)
lib/                    fetcher.ts (xior HTTP client), firebase.ts, intl.ts, utils.ts
global-store/           Zustand stores (user.ts with persist middleware)
config/                 Global configuration
types/                  TypeScript interfaces (user.ts, global.ts)
assets/                 SVG icons
```

## Key Patterns

- **Fetcher** (`lib/fetcher.ts`): Centralized xior instance; base URL from `NEXT_PUBLIC_BASE_URL`. Request interceptor adds `Authorization` header from cookie. Response interceptor clears user state + redirects on 401.
- **User store** (`global-store/user.ts`): Zustand with `persist` middleware (localStorage key `"user"`). Exports `userActionOutsideOfComponent()` for use in fetcher interceptors.
- **Auth flow**: Email sign-up → OTP verification → complete profile. Phone sign-up via Firebase reCAPTCHA. Social login via Firebase popup → backend token exchange. Tokens stored in cookies via `cookies-next`.
- **i18n**: Middleware routes requests by locale. Translations loaded server-side from API. Languages fetched from `v1/rest/languages/active`. RTL detected via language config's `backward` field.
- **UI components**: Built on shadcn/ui with custom variants (e.g., button has `muted`, loading state). Components use `class-variance-authority` + `tailwind-merge`.

## Locales

Currently supported: `uz` (Uzbek), `en` (English, default). Configured in `middleware.ts`.

## Environment Variables

Firebase config and API base URL are set via `NEXT_PUBLIC_*` env vars.
