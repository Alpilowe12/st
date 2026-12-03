# Sticker Studio

Convert a video clip into an animated WhatsApp sticker (WebP, 512×512, under 500 KB), fully in the browser.

- Trim slider (max 10 s), zoom and drag framing, transparent background
- Conversion with ffmpeg.wasm (works on Chrome, Safari, Firefox)
- Share button (Web Share API) and save
- Optional MP4 copy of the same clip with sound

## Deploy
Upload `index.html` to a GitHub repo, then Settings → Pages → Deploy from branch (`main`, `/root`).

Note: WhatsApp stickers do not support audio. Import the WebP into WhatsApp with a sticker app.
