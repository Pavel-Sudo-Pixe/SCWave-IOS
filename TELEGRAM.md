# Connect SCWave as a Telegram Mini App

1. First deploy the SCWave Worker using the steps in [README.md](./README.md).
2. Copy the final HTTPS Worker URL, for example `https://wave-ios.gorkusinpavel.workers.dev`.
3. Open [@BotFather](https://t.me/BotFather). Create a bot with `/newbot` or choose an existing bot.
4. In BotFather, open the bot's Mini App / Web App settings and set the HTTPS Worker URL as the Mini App URL.
5. Assign the Mini App to the bot's menu button or primary launch button.
6. Open the bot chat in Telegram on the iPhone and launch the Mini App.

The player page calls `Telegram.WebApp.ready()` and `expand()` when it detects the Telegram WebApp SDK.

Do not put the bot token into `web/`, JavaScript, or GitHub. It is not needed to open the Mini App.

## Limitations

Telegram Mini Apps run inside Telegram's embedded browser. Telegram and iOS may suspend audio when the user switches apps or locks the screen. For music listening, opening the same Worker URL in Safari and adding it to the home screen is the preferred route.
