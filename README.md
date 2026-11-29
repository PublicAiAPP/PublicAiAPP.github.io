# FamilyCam — turn a spare iPhone into a home camera

[繁體中文說明 → README.zh-TW.md](README.zh-TW.md)

Use one iPhone as a camera and watch it live from other iPhones / iPads.
No app, no account, no cloud storage — it is just a web page.
The interface is currently in Traditional Chinese; button names are given below in both languages.

**Try it:** <https://publicaiapp.github.io/>

![Home, camera, viewer and join screens](docs/screenshots/overview.jpg)

## Features

- 📷 **Camera:** front / back switch, 480p · 720p · 1080p (auto-falls back to 720p if the phone can't encode 1080p), mic on/off, black-screen power saving, camera names
- 📺 **Viewer:** split view for up to 6 cameras, tap to enlarge, listen to audio
- 🏃 **Motion detection:** block-based, catches small movements such as a crawling baby; alarm with adjustable length (1–60 s) and sound (beep / siren / chime), big "Stop alarm" button, event log, live sensitivity meter
- 🔑 **Easy joining**
  - Same Wi-Fi: tap **加入監看** (Join) on the home page and enter the 4-digit PIN shown on the camera
  - Anywhere: enter the 12-character **remote code**, or open a **share link** sent via LINE / iMessage
  - Or scan the QR code
- 🎨 iOS 27 "Liquid Glass" style UI, light / dark home page
- 🔁 Auto-reconnect and auto-update (no stale cache on home-screen web apps)

## How it works

```
 Camera iPhone ──(1) pairing messages──▶ PeerJS signaling server ◀──(1)── Viewer iPad
       │                                                                     ▲
       └──────────(2) encrypted audio/video, directly between devices ───────┘
```

1. A public PeerJS server only introduces the devices to each other (small signaling messages).
2. Audio and video go **peer-to-peer over WebRTC**, encrypted end to end. Nothing is uploaded or recorded.
3. Motion detection runs on the viewer, so the camera phone does no extra work.

See [SECURITY.md](SECURITY.md) for the full security model.

## Use it

1. On the camera iPhone, open the site in **Safari** → **這台當鏡頭** (use as camera) → **開始拍攝** (start), and allow camera + microphone.
2. On another iPhone / iPad:
   - same Wi-Fi: **加入監看** (join) → pick the room → enter the 4-digit PIN, or
   - away from home: **加入監看** → **輸入遠端配對碼** (enter remote code), or open a share link, or scan the QR code.
3. Tip: in Safari, **Share → Add to Home Screen** to open it like an app.

### iPhone limitations

- The camera iPhone must **stay on the camera page with the screen on** — iOS stops the camera when the screen locks or you switch apps. Keep it charging and set *Auto-Lock* to *Never*. Use the 🌙 black-screen button to save power.
- Motion alarms only sound while the viewer page is open and on screen.
- Viewing over 4G/5G works, but video may go through a public TURN relay with no speed guarantee.

## Deploy your own copy

It is a static site — any HTTPS host works. With GitHub Pages:

1. **Fork** this repository.
2. (Optional) rename the fork to `<your-name>.github.io` for a short URL.
3. **Settings → Pages →** *Deploy from a branch*, branch `main`, folder `/ (root)` → **Save**.
4. Open `https://<your-name>.github.io/<repo>/` after a minute or two.

When you change files, bump the number in both `version.json` and `APP_VERSION` in `js/common.js`, and the `?v=` query in the HTML files, so installed home-screen apps pick up the update.

### Configuration

`js/config.js` lets you use your own [PeerJS server](https://github.com/peers/peerjs-server) and STUN/TURN servers (e.g. for reliable remote viewing). Defaults work out of the box.

### Local development

Camera access needs a secure context, so serve the folder over `https://` or `http://localhost`:

```bash
python3 -m http.server 8080
```

## Project structure

```
index.html        home page (choose camera / join)
camera.html       camera
viewer.html       viewer
js/common.js      shared: keys, auth, QR, alarm, motion core, update check
js/camera.js      camera logic
js/viewer.js      viewer logic (incl. motion detection)
js/join.js        "Join": same-Wi-Fi discovery + PIN, remote code
js/config.js      signaling / TURN settings
css/style.css     styles
icons/            app icons and line-icon sprite
vendor/           PeerJS 1.5.5, qrcode-generator 2.0.4 (MIT)
```

## Responsible use

This project is for watching **your own home**, children, elderly relatives or pets.
Do not record or monitor people without their knowledge or consent, and follow the
privacy and surveillance laws where you live. The authors accept no liability for misuse.

## License

[MIT](LICENSE) © 2026 PublicAiAPP. Bundled third-party code: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
