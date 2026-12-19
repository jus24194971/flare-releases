# FLARE v19.4

Your dashboard, your way: tell FLARE what you're testing and it shows the panels for that job.

## What's new

- **Pick the test type at launch.** The launch screen now asks what you're testing: Link Qualification Test,
  Range / antenna test, Noise survey, Throughput (iperf3) or Everything. The dashboard opens with just the panels
  that test needs. Next time it remembers your last pick.
- **Panels you can close and add back.** Every card on the dashboard is a panel. Hit the **✕** on a panel to close it.
  Open **▦ Panels** at the top of the page to add it back, switch the test type, show everything or reset to the
  test type's panels. Your layout is saved with the session.
- **Nothing important disappears mid-test.** The panel running a test stays open while the test runs, and so does
  the LQT panel while its READY TO LAND or RUN FAILED bar is up, whatever you've closed.

## Updating

- When the dashboard offers v19.4, press **Install** (it waits until no test is running). Your settings, ffmpeg and
  the Pi's test videos come along, and your sessions carry on. Sessions from earlier versions open with every panel.
- **Coming from v19.0?** Run your setup once more in the new `flare-v19.4` folder (Ubuntu: `bash setup/setup-linux.sh`;
  Windows: `setup\setup-windows.bat`) so the radio adapter's profile and the firewall rules carry the FLARE name.
  Everything keeps working under the old names until you do.
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
