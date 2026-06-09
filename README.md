# VBT Bar — phone app

A zero-install Progressive Web App that connects to the M5StickC Plus2 VBT
sensor over Bluetooth, shows live reps, logs sets, and builds a per-exercise
**load–velocity profile** to estimate your 1RM and suggest loads for a target
velocity.

## Why a web app
- **Install-free on Android:** open the URL in Chrome/Edge → menu → *Add to Home
  screen*. It then launches full-screen like a native app and works offline.
- No app store, no APK, no developer account.

## Browser support (important)
Web Bluetooth works in **Chrome / Edge on Android and desktop**. It does **not**
work in iOS Safari — on iPhone use the free **Bluefy** browser instead.

## Hosting (needs HTTPS — Web Bluetooth requires a secure context)

### Option A — GitHub Pages (recommended, free)
1. Create a repo and put the contents of this `vbt-app/` folder at its root.
2. Repo → Settings → Pages → Source: *Deploy from branch* → `main` / `/root`.
3. Open the `https://<you>.github.io/<repo>/` URL on your phone and Connect.

### Option B — quick local test on your LAN
Web Bluetooth allows `http://localhost`, but from your phone you need HTTPS.
Easiest local HTTPS:
```bash
npx http-server vbt-app -S -C cert.pem -K key.pem   # after making a self-signed cert
# or use any static host that gives you https (Netlify drop, Cloudflare Pages, etc.)
```
On the same machine you can also just open `http://localhost:8080` in desktop
Chrome to test the BLE flow.

## Using it
1. Power on the sensor (it advertises as **VBT-Sensor**), tap **Connect**.
2. On **Train**, pick the exercise and enter the **bar load** before each set.
3. Lift. Reps stream in live; when the set ends (auto after ~2.5 s still, or
   press the sensor's A button) it's logged against that load.
4. To build a profile, do sets across a few different loads (e.g. 50/70/85%).
   **Profile** then fits load vs velocity, extrapolates your **estimated 1RM**
   at the minimum-velocity threshold, and back-solves the load for any target
   velocity. **History** lists every set and exports CSV.

## How the 1RM estimate works
Mean concentric velocity drops roughly linearly as load rises. The app fits
`velocity = a + b·load` to your logged sets and reads off the load where
velocity hits the exercise's minimum-velocity threshold (MVT) — that's your
estimated 1RM. It only needs the sensor to be *consistent*, not perfectly
accurate, because everything is relative to your own data points. Log ≥3
spread-out loads for a trustworthy fit (watch the R²).
