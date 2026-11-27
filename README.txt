SECOND LOOK — connected static website

PUBLISH
1. Upload all files in this folder to the root of your GitHub repository.
2. Keep GitHub Pages configured to deploy from branch main / root.
3. Wait for the deployment to finish.

SUPABASE
- The website uses the Supabase JavaScript client from jsDelivr.
- Project URL and publishable key are configured in script.js.
- The publishable key is intended for browser use. Do not add a secret/service_role key or database password to this site.
- Contact form inserts into public.contact_messages.
- Analyze form inserts product URL, category and optional notes into public.product_requests.
- Anonymous visitors can submit forms under the RLS policies in the supplied schema.
- The forms do not run AI analysis yet.
- Image upload is intentionally disabled and no image files are stored yet.
- To view submissions, open Supabase -> Table Editor -> contact_messages / product_requests.

SECURITY
- RLS must remain enabled.
- Never grant public read access to contact_messages.
- Do not expose Supabase secret/service_role keys.
- Before a public launch, add rate limiting / CAPTCHA and a secured admin workflow.
