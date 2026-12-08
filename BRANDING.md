# TD-UI branding

TD-UI is a themed build of 3x-ui. Backend, database schema, API routes, CLI
(`x-ui`), service names, install paths (`/etc/x-ui`, `/usr/local/x-ui`) and the Go
module path are unchanged, so updates, backups and scripts keep working.

## What changed

| Area | File |
| --- | --- |
| Colors, radius, font (light / dark / ultra-dark) | `frontend/src/hooks/useTheme.tsx` |
| Page and card backgrounds | `frontend/src/styles/page-shell.css`, `page-cards.css` |
| Sidebar, drawer, brand text | `frontend/src/layouts/AppSidebar.tsx`, `AppSidebar.css` |
| Login page | `frontend/src/pages/login/LoginPage.tsx`, `LoginPage.css` |
| Logo component | `frontend/src/components/brand/BrandMark.tsx` |
| Favicon and PWA icons | `frontend/public/favicon.svg`, `frontend/public/icons/td-ui-*.png`, `manifest.webmanifest` |
| Page titles | `frontend/*.html`, `frontend/src/hooks/usePageTitle.ts` |
| User-facing name in all 14 languages | `internal/web/translation/*.json` |

## Palette

| Token | Light | Dark |
| --- | --- | --- |
| Primary | `#0d9488` (buttons `#0f766e`) | `#2dd4bf` |
| Gradient accent | `#14b8a6` to `#6366f1` | `#5eead4` to `#818cf8` |
| Page background | `#e7edf2` | `#0b1220` |
| Card | `#ffffff` | `#111a2c` |
| Ultra dark page / card | n/a | `#000000` / `#0a0f1a` |

Change the primary color in one place: `BRAND_LIGHT` / `BRAND_DARK` in `useTheme.tsx`.
Replace the logo by editing `BrandMark.tsx` and `public/favicon.svg`, then regenerate the
`td-ui-*.png` files.

## Build

```sh
cd frontend && npm ci && npm run build   # writes internal/web/dist
cd .. && go build -o x-ui main.go        # needs CGO + a C compiler
```

## License

3x-ui is GPL-3.0. Keep `LICENSE` and the upstream attribution when you distribute TD-UI.
