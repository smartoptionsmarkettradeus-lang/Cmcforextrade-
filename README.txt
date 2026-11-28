CMCFOREXTRADE — Admin account management + demo funds requests

This package preserves the existing demo trading site and adds a Demo Funds area where signed-in users can request simulated deposits or withdrawals. Admins can review, approve, or reject requests.

Deployment: upload the contents of this ZIP to the existing GitHub repository connected to Vercel, replacing the old files, then allow Vercel to redeploy.

Important: demo fund approvals update public.demo_accounts.demo_balance in Supabase. The older trading wallet and trade history remain browser-local and are not synchronized with this database balance. This is a demo-only feature; no real money or payments are handled.

The Supabase SQL migration must have been run successfully before using this feature. Never put a Supabase service-role key in this frontend package.
