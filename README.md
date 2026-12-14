# CarePoint local setup

The application uses a local Node.js API to access Supabase. The API listens
only on `127.0.0.1` and asks for a username and password using the browser's
authentication prompt. Do not expose this server to the network.

1. Use Node.js 20.6 or newer.
2. Copy `.env.example` to `.env`.
3. In `.env`, set the Supabase project URL, the project service-role key, and
   a private CarePoint username and password. Use a password with at least 16
   characters. Keep `.env` private and never put the service-role key in the
   browser or share it.
4. Start the server from this folder with `npm start`.
5. Open `http://127.0.0.1:3000`.

The service-role key is used only by the local server. It bypasses Supabase
row-level security, so requests are protected by the server's authentication.
If the earlier public-access policies were applied, run `supabase-rls.sql` in
the Supabase SQL Editor to remove those policies. Do not deploy this local
server as-is or bind it to a public interface.
"# hospital-management-system" 
