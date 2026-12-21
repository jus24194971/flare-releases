# FLARE v19.6

Bring old tests back in: import any FLARE export into your session and work with it like the tests you just ran.

## What's new

- **Import tests.** Hit **⬆ Import** on the Session card and pick a FLARE export: the report folder FLARE writes
  (**Report: all tests**), as a .zip, the folder itself, or its CSV files. You get a quick preview of the tests and
  rows, then one click files them into the session you have open.
- **Works with what you already have.** Exports from this laptop, another laptop or an older FLARE version all read.
  Zip a whole `reports` folder if you like: a test that shows up in more than one report comes in once.
- **Report and Explore, straight away.** Imported tests sit in the test list next to your own, so a new report and
  **📈 Explore** pick them up right away, overlays included. Import the same export twice and nothing doubles up.
- **Sharing with our team.** Testing with the cloud upload off? Zip the report folder and send it over. We can load
  it on our side and dig into the results with you.

## Updating

- When the dashboard offers v19.6, press **Install** (it waits until no test is running). Your settings, ffmpeg and
  the Pi's test videos come along, and your sessions carry on.
- **Coming from v19.0?** Run your setup once more in the new `flare-v19.6` folder (Ubuntu: `bash setup/setup-linux.sh`;
  Windows: `setup\setup-windows.bat`) so the radio adapter's profile and the firewall rules carry the FLARE name.
  Everything keeps working under the old names until you do.
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
