# Malaysia Mobile Keyword Studio

A GitHub Pages-ready static app that allocates one shared keyword per browser profile, builds a balanced Facebook group post prompt, and provides posting guidance. The source list from `index(2).html` is supplied in `keywords.csv` in its original order.

## Files

- `index.html` — the static website.
- `index.html` — the full static app, including the site-owner Supabase settings block. Visitors do not need to configure the site.
- `keywords.csv` — the original 10,000 keyword strings, in source order.
- `supabase-setup.sql` — table, row-level security policy, indexes, and RPC functions.

## Set up the shared keyword pool

1. Create a Supabase project.
2. Open **SQL Editor**, paste the contents of `supabase-setup.sql`, and run it.
3. Open **Table Editor** and choose `keyword_pool`.
4. Use the table’s **Import data from CSV** action and select `keywords.csv`. Import its single `keyword` column; leave `id`, `claimed_by`, and `claimed_at` to their defaults. Keep the CSV row order so keywords are allocated in the original order.
5. Confirm the import with `select count(*) from public.keyword_pool;` in the SQL Editor. It should return `10000`.
6. Open `index.html` in a text editor. Near the bottom, find `window.KEYWORD_APP_CONFIG` and set `url` to your Supabase project URL and `key` to its **publishable key** (recommended) or legacy **anon** key. Save the file.

The browser sends the key in the `apikey` header. This public configuration is shared with every visitor, so use only a publishable key or legacy anon key. Never put a Supabase secret key or legacy `service_role` key in `index.html`, the GitHub repository, or a browser.

The SQL enables row-level security and explicitly denies direct browser access to the table. The browser can call only the status and claim functions. They run with a pinned empty search path and schema-qualified table names. A transaction-level lock serializes assignments, and a unique index prevents a browser ID from holding multiple keywords.

## Publish with GitHub Pages

1. Put `index.html` at the root of a GitHub repository (or configure Pages to publish the folder containing it).
2. Commit and push the file, then enable GitHub Pages in the repository settings.
3. Open the published site. It connects to the Supabase project configured in `index.html`; visitors do not need to enter credentials.

The CSV and SQL are needed to set up Supabase; they do not need to be loaded by the website. Keep them in the repository if you want to retain the setup materials alongside the app.

## Claim behavior and identity

The app creates a random browser ID and saves it with the connection settings in that browser’s local storage. The database atomically assigns the next unclaimed keyword and returns the same keyword to that browser on later visits. The Facebook group search link, prompt, and claim remain available on that browser profile.

This version does not require sign-in. A browser ID is a convenience identifier, not a verified human identity: clearing site data loses access to that browser’s existing claim without releasing it, and a visitor can deliberately create another ID. Add Supabase Auth and bind claims to authenticated user IDs if verified identity, claim recovery, or stronger abuse controls are required.

## App workflow

1. Claim the next available keyword and search Facebook groups for similar discussions.
2. Copy the generated prompt or open ChatGPT/Gemini. The AI buttons copy the prompt and open the assistant; paste it into the chat. The prompt asks for a title, description, hashtags, and matching image instructions while mentioning Tune Talk, CelcomDigi, and U Mobile neutrally.
3. Check each group’s rules, verify current product details, adapt the post to the actual discussion, and avoid repeated or irrelevant promotions.

## Troubleshooting

- **Connection error:** verify the project URL and public key in the `window.KEYWORD_APP_CONFIG` block in `index.html`, and confirm that the SQL script was run in the same Supabase project.
- **Missing RPC function:** after creating the functions, wait briefly for the Data API schema cache to refresh and try again.
- **No keywords available:** check that the CSV import completed and that `keyword_pool` contains 10,000 rows.
- **Search or AI opens without the prompt:** the app copies the prompt first; paste it into the opened assistant. Clipboard access generally requires the published HTTPS site.

Supabase references: [Database functions](https://supabase.com/docs/guides/database/functions), [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security), and [API keys](https://supabase.com/docs/guides/getting-started/api-keys).
