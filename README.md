# The Recipe Box

A recipe collection backed by Cloudflare Pages Functions and D1. The front end keeps all recipe fields from `data.json`, supports searching and shareable links, and provides a create/edit/delete form. Recipe tags and sources suggest values already present in the collection.

## Deploy to Cloudflare

1. Install Node.js, then authenticate Wrangler with `npx wrangler login`.
2. Create the D1 database: `npx wrangler d1 create recipe-box`.
3. Copy the database ID Wrangler prints into `wrangler.toml`, replacing `REPLACE_WITH_DATABASE_ID`.
4. Create its table: `npx wrangler d1 migrations apply recipe-box --remote`.
5. Import the existing recipes once: `node scripts/import-recipes.mjs recipe-box`. The script is safe to rerun; it skips the stable `legacy-<recipe id>` keys already imported.
6. In the Cloudflare dashboard, create a **Pages** project connected to this GitHub repository. Set the production branch to `main`, the build command to blank, and the build output directory to `.`. The `functions/` directory and `wrangler.toml` configure the API and D1 binding.
7. Configure Cloudflare Access to require authentication for the site, including `/api/*`, before enabling public access to the deployment.
8. Push to `main`; Cloudflare Pages will build and deploy the site.

Cloudflare Access provides site authentication; the app does not use a separate recipe edit password. Protect the API paths with the same Access application as the site. To use a local database, run `npx wrangler d1 migrations apply recipe-box --local`, import locally with `node scripts/import-recipes.mjs recipe-box --local`, then run `npx wrangler pages dev .`.

## Import from a recipe URL

In **Add a recipe**, paste a public recipe page URL and choose **Fill fields**. The Pages Function fetches the page, asks Workers AI to extract the recipe, and fills the form for review. It does not save the recipe until **Save recipe** is selected. Some pages block automated fetching or omit recipe details, so extraction may not work for every site.

Enable the feature in Cloudflare: open the Pages project, go to **Settings → Bindings → Add → Workers AI**, and set the binding name to `AI`. Redeploy for the binding to take effect. Workers AI usage can incur charges, including when called during local development. For local Pages development, run `npx wrangler pages dev . --ai=AI`.

## Data model

Recipe details have individual D1 columns, with all nutrition values grouped as one JSON `nutrition` column and edited in one multiline field. D1 has a separate UUID key for stable share links; the original recipe `id` is retained as internal legacy metadata and is not editable in the app. The initial import derives stable database keys from the original IDs. Indexes cover the original ID, name, source, and tags. The single initial migration uses `CREATE TABLE` and creates these indexes; it has no schema upgrade steps.
