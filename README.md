# Almonds

A small installable habit and planning app with Supabase authentication and cloud sync.

## Already configured
- Supabase project URL and publishable key are configured in `index.html`.
- The app uses the `public.user_data` table and relies on Row Level Security.
- The app stores each signed-in user's data in their own row.

## Before first use
1. In Supabase, make sure Authentication > Providers > Email is enabled.
2. Deploy this folder as a static site (for example, with Vercel).
3. In Supabase > Authentication > URL Configuration, set **Site URL** to the deployed website URL.
4. Add the deployed website URL to **Redirect URLs** if Supabase asks for it.
5. Create an account in Almonds and confirm the email if email confirmation is enabled.

Do not add a Supabase secret or service-role key to this app. The publishable key in the browser is intended for public client use; database access is protected by the table's Row Level Security policies.

## Notes
- The first account that signs in on a browser may import the app's existing local data.
- Later changes are saved locally and synced to that signed-in account.
- Uploaded vision-board images are resized and compressed before saving.
