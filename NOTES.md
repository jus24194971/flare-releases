# FLARE v19.0

This is the first public release of **FLARE** (Flight Link Analysis & Range Evaluation): the field kit for testing
Doodle Labs Mesh Rider links between a drone and its ground station. Plug the laptop into the ground radio, open the
dashboard, and FLARE logs every radio on the mesh once a second, measures the drone's video and C2 stream as it
arrives, runs the qualification test, and writes a report from what it recorded. No cloud account needed: everything
stays on the laptop.

## What you get

- **Live link view.** Every radio that answers is found and polled once a second: signal and noise, link rates and
  throughput, peers, pings and GPS. Radios can power up in any order and join the page as they come up.
- **Link Qualification Test (LQT).** One press of Go retunes both radios to the frequency you type, runs baseline,
  nominal-load and peak-load steps (static and rotating), judges each step against the pass criteria (video loss,
  C2 loss, frame rate, delivered rate) and brings the radios home. By default nothing else crosses the air link while
  a run is going, so the numbers are the link's own. READY TO LAND tells the ground crew when it is done.
- **Noise surveys** over the centres you list, **frequency checks** before a flight, and **iperf3 between radios**.
- **Drone video and C2**: received, measured and recorded without re-encoding. The drone's Raspberry Pi software
  (doodlecam 19.0) is in the download, in `pi-camera/`.
- **Reports** in HTML, CSV and Markdown, built from the session's own database, with the results log, per-frequency
  verdicts, the session timeline and the recordings.
- **The FLARE look**, dark or light (for sunlight): the dashboard, the reports, the drone Pi's panel and every page
  FLARE opens share it, and it needs nothing from the internet, so it looks the same offline. The dashboard opens
  with the FLARE splash; a click or any key skips it, and the dashboard is already running underneath. Reports
  print light.
- **Windows, macOS and Ubuntu 22.04+.** Python 3.9 or newer, standard library only.
- **Updates that ask first.** FLARE checks for a newer release when it starts and shows it in the dashboard. It
  installs only when you press Install, never during a test, and only a release signed with the FLARE release key.
  The new version unpacks next to the old one and keeps your settings.

## Getting started

1. Unpack the download anywhere you like and read `docs/README-FIRST.txt`.
2. Run the setup once: `setup\setup-windows.bat` (Windows), `setup/setup-mac.command` (macOS) or
   `bash setup/setup-linux.sh` (Ubuntu). It checks and installs what the first run needs and says what it is doing.
3. Start FLARE: `run-windows.bat`, `setup/connect-radio.command`, or the **FLARE** icon on Ubuntu. Name the session
   and the dashboard opens at `http://localhost:8080/`.
4. Drone Pi: copy the `pi-camera` folder to the Pi and run `sudo bash install.sh` in it (later: `sudo bash update.sh`),
   or let `pi-camera/provision-pi` do both from the laptop. `pi-camera/README.md` has the details.

## Good to know

- **Radios on a network other than 10.223.x.x?** Add `"radio_subnet": "10.101"` (the first two numbers of your
  /16) to `config.json` and run the setup again. The Ubuntu and macOS setups set the laptop's address for you; on
  Windows, set the radio-side adapter's address by hand.
- **Test videos.** The Pi's test-video source and the LQT reference stream play H.264 files that are too big to ship.
  Make them from your own footage with `tools/make-lqt-video.py` (it uses ffmpeg; `tools/get-ffmpeg` fetches it) and
  copy `pi-camera/media` to the Pi.
- **The LQT reference stream needs doodlecam 19.0** on the Pi. FLARE tells you when the Pi runs an older version.

## Coming from an earlier kit?

- Sessions you already have open as before: their results and verdicts are unchanged. The LQT card forgets its
  bandwidth, ticked steps, recent centres and radio picks once per older session; pick them again.
- Results files that earlier versions wrote keep their names. New reports write `lqt_results.csv` and
  `lqt_results.md`.
- Ubuntu: the app-list icon is now called **FLARE**. The next time you run `setup/setup-linux.sh` it rewrites the
  icon, and puts the desktop icon back if you had deleted it.
- Update the drone's Pi with `sudo bash update.sh` from the new `pi-camera` folder. Test videos you already made
  keep playing.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.

Stuck? Copy the text in the FLARE window and send it to your Doodle Labs contact.
