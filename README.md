# SCWave

SCWave contains a native iOS project and a web player. The web version is designed to open from a link, install on a phone home screen, and run as a Telegram Mini App.

## Deploy the web player to Cloudflare Workers

This repository is configured for a **Cloudflare Worker with Static Assets**, not Cloudflare Pages.

The deployment configuration is in `wrangler.jsonc`:
- Worker name: `wave-ios`
- Static website directory: `web/`
- Worker entry point: `worker/index.js`
- SoundCloud API proxy: `/api/*`
- Public SoundCloud client ID discovery: `/api/client-id`

### Connect GitHub in Cloudflare

1. Open the Cloudflare project named `wave-ios`.
2. In **Settings → Builds**, confirm the connected repository is `Pavel-Sudo-Pixe/SCWave-IOS` and the production branch is `web-pwa`.
3. Set the root directory to the repository root (`/` or blank).
4. Leave **Build command** empty.
5. Set **Deploy command** to `npm run deploy`.
6. Save the settings and trigger a new deployment.

The deployment script uses Wrangler and reads `wrangler.jsonc`. The static assets are taken from `web/`; do not set a separate Build output directory for this Worker deployment.

The configured Worker URL should be `https://wave-ios.gorkusinpavel.workers.dev`. If your Cloudflare account assigned a different Worker name, change the `name` field in `wrangler.jsonc` to the exact deployed Worker name before the next deployment.

### Install on iPhone

1. Open the deployed HTTPS Worker URL in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Confirm. Launch SCWave from the new home-screen icon.

On Android, open the URL in Chrome and choose **Install app** or **Add to Home screen**.

## Telegram Mini App

After the website works, assign the same HTTPS Worker URL to a Telegram bot using [@BotFather](https://t.me/BotFather). Follow [TELEGRAM.md](./TELEGRAM.md). A separate backend bot server is not required just to open the Mini App.

Do not put a Telegram bot token into this repository or browser JavaScript.

## Web version limitations

- SoundCloud API calls are routed through the Worker. Client ID discovery inspects SoundCloud's public frontend assets; this can break if SoundCloud changes its website or restricts those assets.
- The old Android/iOS cookie login using `oauth_token` cannot be reused on an ordinary web page. A page hosted on a different domain cannot read SoundCloud's private cookies. The web player is currently aimed at public tracks and public profiles; the old cookie-login button displays an explanation instead of attempting an incompatible flow. Empty or invalid responses from `/api/client-id` now produce a descriptive message instead of `Unexpected end of JSON input`.
- Full SoundCloud account authorization and account actions are not implemented. They need a supported OAuth flow for a registered application with an allowed redirect URL.
- Media Session exposes track metadata and supported browser controls. Safari/iOS and Telegram may still suspend a SoundCloud iframe when the phone is locked or the app is backgrounded. Background playback is not guaranteed, especially inside Telegram.
- The service worker caches only the application shell. Search and streaming require an internet connection.
- Cloudflare deployment and playback have not yet been verified on a real iPhone or Android phone. After deployment, test search, playback, profile links, track switching, and screen locking.

## Native iOS project

The Swift sources and Xcode project remain in `SCWave.xcodeproj` and `SCWave-iOS/`. An Xcode build has not been run in this environment.

## Source

The original Android HTML page is preserved at `SCWave-iOS/WebPlayer/index.html`. The web version in `web/` includes the browser bridge, PWA manifest and Telegram integration.

<!-- Cloudflare deployment trigger: 2026-12-19 web PWA login diagnostic update -->
