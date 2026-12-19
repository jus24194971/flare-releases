# FLARE v19.2

One switch: cloud upload, right from the dashboard.

## What's new

- **Cloud upload, on or off from the dashboard.** Click **local only** at the top right of the dashboard, tick
  **Upload sessions to the FLARE cloud**, paste your organisation's push key and press **Save**. FLARE starts
  uploading straight away: no restart, no config.json editing. Untick it and your sessions stay on the laptop. The
  key stays saved for next time, and only the laptop's own browser can change any of it.

Everything from v19.1 is in here too: FLARE in every name you read, and the optional FLARE cloud.

## Updating

- When the dashboard offers v19.2, press **Install** (it waits until no test is running). Your settings, ffmpeg and
  the Pi's test videos come along, and your sessions carry on.
- **Coming from v19.0?** Run your setup once more in the new `flare-v19.2` folder (Ubuntu: `bash setup/setup-linux.sh`;
  Windows: `setup\setup-windows.bat`) so the radio adapter's profile and the firewall rules carry the FLARE name.
  Everything keeps working under the old names until you do.
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
