# FLARE v19.7

One page to start a session. No more stack of pop-up windows: FLARE opens a launch page in your browser, in the same
look as the dashboard, and every choice is right there.

## What's new

- **The launch page.** Start FLARE and your browser opens **Start a session**. Name a new session, or pick one from
  **On this laptop** to keep adding to it. Every session on the laptop is listed with its test count, its test type
  and when you last used it.
- **Pick the test.** Link Qualification Test, Range / antenna test, Noise survey, Throughput or Everything, as tiles.
  The dashboard opens with that test's panels, and you can still switch from **Panels** at the top of the page.
- **Pick where the results go.** **This laptop only**, or **This laptop + the FLARE cloud** with your organisation's
  push key. Cloud upload needs a FLARE account at flare.doodlelabs.dev: no account yet? **Sign up** right from the
  page, and once you're approved we send your organisation's push key.
- **Press Start.** The same tab turns into the dashboard. Nothing talks to the radios until you press Start, and
  **Quit FLARE** closes it without recording anything.
- **No browser?** FLARE asks the same questions in a window, as before.

## Updating

- When the dashboard offers v19.7, press **Install** (it waits until no test is running). Your settings, ffmpeg and
  the Pi's test videos come along, and your sessions carry on. The update restarts straight into the session you
  had open; the launch page shows from the next start.
- **Coming from v19.0?** Run your setup once more in the new `flare-v19.7` folder (Ubuntu: `bash setup/setup-linux.sh`;
  Windows: `setup\setup-windows.bat`) so the radio adapter's profile and the firewall rules carry the FLARE name.
  Everything keeps working under the old names until you do.
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
