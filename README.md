# President Online

A multiplayer President card game for 4, 5, or 8 seats. Friends join using the room code or invite link. Empty seats become bots when the host starts.

## Free, quick setup on Netlify

This version uses Netlify Functions for the game server and Netlify Blobs for room storage. It does not need Supabase or a separate server. Netlify Blobs is included on the free plan, which has a monthly usage limit; if the limit is reached, the project pauses until credits reset. The free plan has a hard limit, so it will not charge you for extra usage. See [Netlify's free plan details](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/).

1. Download and unzip this project.
2. Create a GitHub repository and upload the unzipped project files.
3. In Netlify, choose **Add new project → Import an existing project**, connect GitHub, and select the repository.
4. Set the build settings to:
   - Build command: `npm install`
   - Publish directory: `public`
   - Functions directory: `netlify/functions`
5. Deploy. Netlify will give you a site address. If the new site is private, use Netlify's publish option to make it public.
6. Open the public site, create a room, and share the invite link with your friends.

No database setup or secret keys are needed. The API uses Netlify Blobs' site-wide store, so room data is shared across function requests and retained between deploys. See [Netlify Blobs documentation](https://docs.netlify.com/build/data-and-storage/netlify-blobs/).

## Room basics

- The host picks 4, 5, or 8 seats.
- Friends can join while the room is in the lobby.
- Any remaining seats are filled by bots when the host starts.
- Refreshing the page is okay; reopen the invite link in the same browser to rejoin. Updates are checked every 3 seconds. Close the game tab when your group is done to avoid unnecessary usage.
- The host starts the next round after everyone finishes.

## Project files

- `public/` — browser game
- `netlify/functions/api.js` — game server and room API
- `netlify/functions/lib/` — card game rules
- `netlify.toml` — Netlify deploy settings

