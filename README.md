# Slack emoji maker

Turn any image or GIF into a Slack-ready custom emoji, right in your browser. Drop a file, get a 128&times;128 image under Slack's 128&nbsp;KB limit, with transparency kept and animation intact.

No uploads, no server, no build step. It is a single HTML file that runs entirely on your machine.

![Slack emoji maker screenshot](docs/screenshot.png)

## Try it

Live version: **https://nanwer.github.io/slack-emoji-maker/**

Or run it locally: download `index.html` and open it in any modern browser. That is the whole app.

## What it does

- **Static images** (PNG, JPG, WebP) are resized to a clean 128&times;128 PNG with transparency preserved.
- **Animated GIFs** are decoded frame by frame, rescaled, and re-encoded as a new GIF, keeping the timing and the loop.
- **Auto-fit under 128&nbsp;KB.** If an animated GIF comes out too large, it reduces the colour palette (256, then 128, 64, 32) and, if still needed, thins out frames until it fits, and it tells you what it did.
- **Transparency survives** both the resize and the GIF re-encode, so your emoji sits cleanly on any Slack theme.

## Controls

- **Fit:** Contain, Cover, or Stretch.
- **Background:** transparent by default, or pick white, black, or any custom colour for the padding behind a Contain fit.
- **Zoom** slider, plus drag directly on the preview to reposition the crop.
- **Freeze to a still PNG** for animated files, if you want a single frame instead of the animation.
- **Emoji name** field that follows Slack's naming rules (lowercase, numbers, underscores) and becomes the download filename.

The preview shows your emoji at real Slack sizes, inline in a message and as a reaction, on both light and dark themes, with a live byte counter against the 128&nbsp;KB cap.

## How to add the result to Slack

1. In Slack, click the emoji button in any message box and choose **Add Emoji** (or go to your workspace name then **Tools & settings**, **Customise workspace**, **Emoji**).
2. Upload the file this tool made.
3. Give it a name and save. It is available to the whole workspace right away.

Custom emoji upload is on the desktop app and the browser only, not the mobile app.

## Slack specs it targets

| Requirement | Value |
| --- | --- |
| Dimensions | 128&times;128 px, square |
| File size | under 128&nbsp;KB (hard limit) |
| Static format | PNG (transparency supported) |
| Animated format | GIF |

## How it works

The tricky part is animated GIFs. A canvas can only read a single frame from a GIF, so the tool uses a real GIF decoder to pull every frame (handling frame disposal so you do not get ghosting trails), redraws each one onto a 128&times;128 canvas with your fit and crop, then re-encodes a fresh GIF with a colour quantiser. Everything happens client-side.

Two small, dependency-free libraries are inlined into `index.html` so the file works offline with nothing to install:

- [omggif](https://github.com/deanm/omggif) by Dean McNamee, for GIF decoding.
- [gifenc](https://github.com/mattdesl/gifenc) by Matt DesLauriers, for GIF encoding and colour quantisation.

Both are MIT licensed. Their notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Privacy

Everything runs in your browser. No image ever leaves your device, and there is no analytics or tracking of any kind.

## Contributing

Issues and pull requests are welcome. Because it is a single file, the easiest way to work on it is to open `index.html`, edit, and refresh.

## License

MIT. See [LICENSE](LICENSE).
