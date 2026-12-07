# Kunora

Kunora is a lightweight daily planner that runs in the browser.

## Run the app

Open `index.html` in a browser. No build step is required. Tasks and focus time are saved locally by default.

Sign in with an email link from **Hisob** to sync tasks and focus time across devices with Supabase. The app remains usable in local mode if the Supabase client cannot load.

## Supabase

The browser client uses the project's public publishable key. Never replace it with a secret or service-role key.

Before deploying, set the Supabase Auth Site URL and add the deployed app URL to the allowed redirect URLs. Email authentication must be enabled. Supabase's default magic-link flow returns users to the configured Site URL.

Signed-in data is read from the authenticated user's `public.app_state` row and saved through `save_state`. Kunora stores its payload under `data.kunora`, preserving other applications' keys in the shared row. Row access is governed by the table's existing RLS policy.

The Supabase JavaScript client is loaded from jsDelivr at the pinned version `2.120.0`.
