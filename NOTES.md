# FLARE v19.3

A launch screen that asks the one question that matters before you fly: where do the results go?

## What's new

- **Choose local or cloud when you start.** The window FLARE opens with now asks two things: the session's name, as
  before, and where its results go. Pick **This laptop only** and everything stays on this computer. Pick **Upload to
  the FLARE cloud** and your team follows the session live and reads it afterwards. First time on the cloud? Paste
  your organisation's push key right there. It's saved for next time, so after that it's one click.
- **Same FLARE either way.** The dashboard, the tests and the reports work exactly the same whichever you pick. The
  cloud only mirrors what the laptop records, and the **local only** / **mirroring to cloud** switch at the top right
  of the dashboard still changes it mid-session.

## Updating

- When the dashboard offers v19.3, press **Install** (it waits until no test is running). Your settings, ffmpeg and
  the Pi's test videos come along, and your sessions carry on.
- **Coming from v19.0?** Run your setup once more in the new `flare-v19.3` folder (Ubuntu: `bash setup/setup-linux.sh`;
  Windows: `setup\setup-windows.bat`) so the radio adapter's profile and the firewall rules carry the FLARE name.
  Everything keeps working under the old names until you do.
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
