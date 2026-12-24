# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and Oxlint's TypeScript related rules in your project.

## Production content and administration

The Vercel frontend requires `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in the **Production** environment. Use the public/anon key, never the service-role key. The schema, public read policies and admin-only write policies are in `supabase/setup.sql`. Verify the signed-in admin's email is in `admin_users`; do not disable row-level security.

Home, About and Careers banner fields are shared with their existing page content rows in `site_content`. The Banners editor writes to those same rows and keeps separate banner sections in the `banners` row. Existing live page rows take precedence over stale duplicate banner values. Missing rows are not seeded or overwritten automatically. If unpublished browser-only changes exist, manually review and re-enter them after deployment. A successful save means the database has returned all updated keys; visitors refresh on focus, navigation/reload, and every 30 seconds while viewing the site.

The Express server is a loopback-only local development utility, not the production backend. For local development login without Supabase, set `SMS_LOCAL_ADMIN_EMAIL` and `SMS_LOCAL_ADMIN_PASSWORD` in the shell before starting `npm run server`. Never use real production passwords for local development. Any credentials historically committed to Git must be rotated if they were ever reused. No database migration is required for this release.

### Verification

Run `npm ci`, `node --test tests/banner-sync.test.mjs`, `npm run lint`, and `npm run build`. After deploying, check the responsive public catalogue and admin Product Catalog Manager at normal browser zoom. Test a reversible edit in a safe environment, refresh in a separate logged-out browser, and confirm the database row and public page match.
