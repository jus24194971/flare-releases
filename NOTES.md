# FLARE v19.5

Explore comes to the laptop: overlay any of your session's tests on the same charts, right in the field, no
internet needed.

## What's new

- **Explore, on your laptop.** Hit **📈 Explore** on the Session card. A new tab opens with the tests you ticked
  (or your last four) stacked on the same panels, one colour per test. It's the same Explore as the FLARE cloud,
  running from this laptop's own session data, so it works with the cloud upload off and no network at all.
- **Any metric, your way.** Plot RSSI, SNR, rates, retries, throughput, ping time and loss, video and C2, noise and
  GPS over time, or against distance. Line tests up from their own start or on the clock, combine a test's links or
  show each one, smooth the noise, and compare tests side by side with per-test bars.
- **Zoom in, save the view.** Drag across a chart to zoom every panel to that stretch; double-click to zoom back out.
  Your tests, panels and options live in the page address, so **Copy link** brings you straight back. **Views** has
  ready-made layouts (link quality, range, video, throughput, radio and noise) and keeps your own in the browser.
- **Same links as the cloud.** A view copied from the FLARE cloud's Explore opens on the laptop that holds that session.

## Updating

- When the dashboard offers v19.5, press **Install** (it waits until no test is running). Your settings, ffmpeg and
  the Pi's test videos come along, and your sessions carry on, so every test you've already run is ready to explore.
- **Coming from v19.0?** Run your setup once more in the new `flare-v19.5` folder (Ubuntu: `bash setup/setup-linux.sh`;
  Windows: `setup\setup-windows.bat`) so the radio adapter's profile and the firewall rules carry the FLARE name.
  Everything keeps working under the old names until you do.
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
