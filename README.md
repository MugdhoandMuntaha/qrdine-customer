# QR Dine — Customer Web App

Bold food-pop customer QR menu with Supabase Auth (login, signup, magic link & callback), live in-app camera QR scanner, dish customization, cart checkout, loyalty rewards, and real-time order tracking.

> Standalone build of `apps/customer` from the [qrdine_bd](https://github.com/MugdhoandMuntaha/qrdine_bd) monorepo. Includes bundled `@qrdine/ui` at `./packages/ui` so it installs and builds independently (e.g. on Vercel).

## Local Development

```bash
npm install
npm run dev
```

Runs on **http://localhost:3001** (proxies `/api/*` to `API_INTERNAL_URL`, defaulting to `http://localhost:3000`).

## Environment Variables
- `API_INTERNAL_URL` — URL of your deployed `qrdine-api` backend (default: `http://localhost:3000`)
- `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_CUSTOMER_URL`, `NEXT_PUBLIC_ADMIN_URL`, `NEXT_PUBLIC_STAFF_URL`, `NEXT_PUBLIC_KITCHEN_URL`, `NEXT_PUBLIC_SUPER_ADMIN_URL` — cross-app links in production
