# 🌹 Rose of 117 Languages

**22,186 ways to say "I love you". One rose. Pure code.**

A 3D rose where every petal, leaf and stem is made of text: "I love you" written 22,186 times in 117 languages, from Tagalog and Ilocano to Korean, Arabic and French. The words fly in from every direction, pack into a glowing bud, grow a stem, and bloom. Then the camera dives into the petals to read individual languages up close.

![Rose of 117 Languages](docs/preview.jpg)

> *Happy 32nd Monthsary, my baby. Thirty-two months, countless memories, and a thousand reasons to love you. If I could live a thousand lifetimes, I would still choose you in every single one. ❤️*

---

## ✨ What it does

| Phase | What you see |
| --- | --- |
| **bud** | Thousands of phrases stream in from space and pack into a hot-pink bud |
| **stem** | A green stem, sepals and veined leaves grow word by word |
| **bloom** | The petals unfurl from outer to inner, then the camera glides across the petal text |
| **read** | The camera zooms onto real words on the petals: English, Tagalog, Ilocano, Cebuano, French |
| **love** | Pull back to the full rose, then the quote fades in |
| **explore** | Your turn: orbit, zoom and search any language |

The page is laid out as a 9:16 reel (720×1280) with live counters, phase chips, a "now reading" language card and a terminal that logs every language as it lands.

## 🧠 How it works

- **Every visible element is an instanced text quad.** There's no rose model and no image. All 22,186 phrases are drawn in a few GPU draw calls.
- A **4096×4096 glyph atlas** is generated on a canvas at startup, using Google Noto fonts so every script renders correctly.
- **Custom GLSL shaders** morph each word from scattered → bud → bloom positions and orient it along the petal surface.
- A **timeline** drives the camera path, the bloom progress and the UI, so it can be rendered frame by frame into a smooth video.

## 🚀 Run it

You need [Node.js](https://nodejs.org) 18 or newer and an internet connection (for the fonts).

```bash
cd rose-of-117-languages
npm install
npm run dev
```

Open http://localhost:5173. The rose fills the whole window. Add `?reel` to the URL to see the 9:16 reel layout instead.

### 🎮 Explore it yourself

After the intro plays (or when you hit **skip intro**), the rose is yours to explore:

| Do this | To |
| --- | --- |
| **Drag** / **scroll** | rotate around the rose / zoom in and out |
| Type in **search** (or just start typing) | find any of the 117 languages by name *or* by the phrase itself (`tagalog`, `ay-ayaten ka`, `je t'aime`) |
| **Enter** / click a result | fly the camera to a real word of that language on the petals |
| **Esc** / **overview** | fly back out to the whole rose |
| **Space** / **replay** | play the intro again |
| **F** / **fullscreen** | toggle fullscreen |

## 🎬 Export the reel as MP4

Rendering uses headless Chrome plus [ffmpeg](https://ffmpeg.org) (both must be installed):

```bash
npm run render         # → out/rose-117-languages.mp4  (1080×1920, 30 fps)
npm run stills         # → out/still_<t>.png  quick preview frames
```

Each frame is rendered at an exact timestamp, so the video is smooth even on a slow machine.

## 🛠 Make it yours

| Want to change… | Edit |
| --- | --- |
| Which languages get the close-up zoom | `SPOT_LANGS` in `src/main.js` |
| Timing of the zoom-ins / total length | `SPOT_START`, `SPOT_DUR`, `DURATION` in `src/main.js` |
| Caption, chips, layout | `index.html`, `src/style.css` |
| Terminal log lines | `buildLog()` in `src/ui.js` |
| Phrases and fonts | `src/rose/data/languages.ts` |
| Rose shape, colours, bloom timing | `src/rose/graphics/` |

## 📁 Project structure

```
index.html            reel layout
src/main.js           scene, camera, language zoom-ins, explore mode + search, render hooks
src/ui.js             counters, phase chips, language card, terminal log
src/style.css         styling
src/rose/             rose geometry, shaders, glyph atlas, timeline, language data
render.mjs            frame-by-frame MP4 / PNG exporter
```

---

## 📄 License

[MIT](LICENSE): free to use, copy, modify and share, including commercially. Just keep the license notice.
