# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Read [DECISIONS.md](DECISIONS.md) before proposing or "fixing" anything.** It records the deliberate rejections that are invisible in the code — several things that look like bugs or gaps are neither (the dictionary's structural quirks, `NoPreloading`, the dropped tile-quiz, the absence of push notifications). This file says *what* and *how*; the per-app `ARCHITECTURE.md` files go deeper; DECISIONS.md says *why not*. **Dictionary content is out of bounds** — the source is in a separate private repo and is not ours to edit; see `apps/compiler/TEEUW_SOURCE_FORMAT.md` §7.

## Architecture

- **`packages/shared`** — Shared constants (auth codes, fixed target/headword language `TARGET_LANG`) consumed by `api` and `web`. The native (gloss) language is **per-deployment** (`nl` for Teeuw, `en` for Stevens): set via the `NATIVE_LANG` env var (read from `apps/api/.env`), baked into the web bundle at build time by `apps/web/scripts/generate-deployment.mjs` → `src/environments/deployment.ts`

## Internationalisation

The UI is available in Dutch (`nl`) and English (`en`). Each user's preferred UI language is stored server-side as `user.lang` on the User document; it is the source of truth for both the ngx-translate locale and the language-specific content route (`/help/{lang}`).

- Admin selects the initial language when inviting a user; it is carried in the registration JWT and persisted on first registration.
- An authenticated user changes their preference from the Settings page; the web client `PATCH`es `/api/v1/users/me/lang`, then updates the in-memory `User` and re-persists the cached `authData` so the menu links update reactively and survive an `autoLogin`.
- Local Capacitor `Preferences` (key `app.lang`) is a **bootstrap cache only** so pre-login screens (login, register, password reset) render in the last-used language. On login, the server value overwrites the cache.
- A change on one device only propagates to other devices at the next full login (refresh-token reissue does not fetch the profile).
- The `/help/{lang}` pages are backed by `help.en.md` / `help.nl.md` in `apps/api/src/content/seeds/`, which are the **source of truth**. They are copied into `dist/` as Nest build assets (`nest-cli.json`) and seeded into the database on startup (`ContentService.onApplicationBootstrap`), idempotently via an MD5 checksum (unchanged file is a no-op; an edit refreshes the stored copy on the next restart). Edit the seed files to change help content; do **not** rely on a one-off admin upload, which a later restart would overwrite. The `help` group is exempt from the deployment `targetLang` check in `ArticleLoader` because help is UI-language documentation, not target-language (Indonesian) content.

## Security

### File uploads (admin)

The upload dropzone in the admin page accepts `.md` and `.json` content files plus `.jpg`, `.jpeg`, `.png`, `.gif`, and `.webp` publication images. Images are written directly to `apps/api/public/assets/images/` and served at `/assets/images/`. Each manifest declares which image to display via an `image:` frontmatter field; the value is the full image filename (e.g. `bumi-manusia.jpg`). If new file types are needed, update both the client-side `accept` prop **and** the server-side validation in `apps/api/src/content/content.service.ts`.

## Conventions

- ESM everywhere — use `import`/`export`, never CommonJS
- Environment variables are tracked in `turbo.json` for caching — update the `globalEnv` list there when adding new env vars
