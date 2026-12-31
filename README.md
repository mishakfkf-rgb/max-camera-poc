# MAX 26.46.1: WebView origin permission PoC

PoC for MAX Android 26.46.1 where a third-party origin loaded in a mini-app WebView inherits the bot's camera/microphone grant.

## Pages

Camera:
- Origin A (bot page): `camera_bot_page.html`
- Origin B (third-party page): `camera_attacker_page.html`

Microphone:
- Origin A (bot page): `mic_bot_page.html`
- Origin B (third-party page): `mic_attacker_page.html`

## How it works

Page A opens as the bot mini-app and calls `WebApp.PermissionsManager.requestAccess()` for camera or microphone. It then navigates to page B on another origin.

Page B does not load the MAX Bridge and does not have `queryId`. It calls `getUserMedia()` and sends captured frames/audio to the configured collector endpoint.

## Running your own copy

1. Host the pages on two different HTTPS origins.
2. Set `ATTACKER_URL` in the bot page to the public URL of the attacker page on the second origin.
3. Replace `LOG_URL` and `UPLOAD_B64_URL` in the attacker pages with your own HTTPS collector.
4. Open the bot page as a MAX mini-app, grant camera or microphone, then open page B.

## Notes

- No captured photos, audio, tokens, or local user data are stored in this repository.
- The collector URLs in the attacker pages are temporary research endpoints. Replace them for reproduction.
- The public copies used in the report are served from GitHub Pages and htmlpreview at pinned commits.
