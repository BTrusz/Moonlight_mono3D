<p align="center">
  <i>Merry Christmas! 🎄</i>
</p>

<h1 align="center" style="font-size:320%">🌙 Moonlight mono3D</h1>

<p align="center">
  <b>Real-time 3D conversion for the LumePad2</b> - the glasses-free 3D tablet from Leia, Inc.
</p>

<h3 align="center">🎬 Every stream Sunshine can send - now glasses-free 3D on your LumePad2, in real time!</h3>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-preview-orange">
  <img alt="Platform" src="https://img.shields.io/badge/platform-LumePad2-blue">
  <img alt="Mode" src="https://img.shields.io/badge/mode-real--time_3D-green">
</p>

---

## ⚡ TL;DR <a href="https://github.com/BTrusz/Moonlight_mono3D/releases">Download Moonlight mono3D</a>

- 🖐️ **Hold three fingertips on the screen for 0.5 s** to toggle 3D mode.
- 🎚️ A **disparity-gain slider** is hidden along the right edge.

**Finally!** You can now view anything in 3D on your LumePad2 without the
browse-copy-and-wait routine. Local or NAS-hosted content, DVDs, Blu-rays, streaming
services, and other sources can be viewed in 3D - converted in real time by your
LumePad2. The enhancement that was "left as an exercise for the reader" by the previous maintainer has arrived!


> [!NOTE]
> Some applications may need **GPU acceleration disabled** allowing Sunshine to stream them from your PC.
> This real-time 3D conversion build is intended for **content viewing, not gaming**.
> The previous <a href="https://github.com/LeiaInc/Moonlight3D">Moonlight3D</a> release for SBS games is the better choice  it has a faster display path and
> lower CPU demand on the tablet.


---

## 🎮 How to use

3D conversion mode is toggled by a **three-finger touch**. Hold the touch for **at
least half a second** before releasing. This is the same 3D-mode toggle used by the
previously released SBS 3D Moonlight build.

> [!TIP]
> I did not have much luck with the three-finger toggle until recently. I usually
> triggered 3D mode by **tapping with two fingers twice**, waiting a moment between taps.

### 🎚️ Disparity-gain slider

The slider is **hidden along the right edge**. Use it to adjust your comfort with the
3D depth effect.

- If you see **left/right eye crosstalk** or **jittering imagery while sitting still**
  (the face tracker is always adjusting convergence), turn the gain down.
- For me, **25–33%** usually works best. The default is **50%**, matching other Leia
  LumePad app defaults.

The source lens type or the video player's frame zoom (used to remove letterboxing)
can also affect viewing comfort.

> [!WARNING]
> If the 3D effect is not comfortable or enjoyable (or if it feels like *"just a
> distraction"*)  **do not use this program.**

---

## ⚙️ Recommended settings

### Moonlight client

| Setting | Value | Notes |
|---|---|---|
| Maximum resolution | `1080p` | Sometimes `720p` can reduce eye strain |
| Frame rate | `30 fps` | |
| Bitrate | `10 Mbps` | |

### Sunshine server

| Setting | Value | Notes |
|---|---|---|
| Minimum frame rate | `20 fps` | |
| Maximum bitrate | `25,000 kbit/s` | |
| FEC | `0` | Disable this if you are on a reliable LAN |

---

## 🔧 Troubleshooting

**Audio glitches, clicking, or static on the tablet?**

1. Reset your **Wi-Fi router/access point**, or
2. Reduce the **source volume** on the Sunshine server.

Resetting the Wi-Fi access point **always** fixed my audio issues.

---

## ⚠️ Known issues *(likely will not be fixed)*

- 💥 App randomly crashes when starting.
- 🎚️ The disparity-gain slider is always available in both modes.
- 🌫️ The image quality may look soft. I tested this thoroughly and believe it is a
  side effect of **Leia's internal pipeline**.

---

## 📝 Note

If you are still waiting for **LeiaTube** to fix itself, try this build. Alternatively:

1. Use **YTDLnis** to fetch the video *(restricting the resolution options hiding deep
   in the configuration UI)*
2. Then use **LeiaPlayer** to watch it afterward.

---

## ⚖️ Disclaimer

This is an independent, community-made project. **I am not affiliated with, endorsed
by, or associated with Leia, Inc.**, its LumePad products, or any of their subsidiaries.
"LumePad" and "Leia" are trademarks of their respective owners and are used here only
to describe compatibility. Moonlight and Sunshine are independent open-source projects;
this build is likewise unofficial and unendorsed by their authors.

Use at your own risk  the software is provided "as is", without warranty of any kind.

---

<p align="center"><i>Test build: sideload the APK to install (allow the prompt when Android asks).<br>
Based on moonlight-android (GPLv3); source coming soon.</i></p>
