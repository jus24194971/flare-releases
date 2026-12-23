# FLARE v19.9

FLARE has a new look, built from its home page: the numbers that matter on top, live graphs you can read at a glance,
and panels you put where you want them. And your radios can sit on any network: type it on the launch page, and FLARE
sets this laptop's address to match.

## What's new

- **The dashboard, redesigned.** Tiles on top tell you how the test is going: what's running and how long is left, the
  drone link, the video or the throughput, the loss, the distance. One line under them says what to do now. No scrolling
  during a run.
- **Live graphs.** Signal, noise, speed, video and ping, over time or against distance, with every limit drawn and named.
  Click a link to bring it to the front. A gap in the data stays a gap in the line.
- **Your layout.** Drag a panel by its grip, fold it, stretch it, or change the width of the columns. FLARE remembers it
  for the session, and **Reset the layout** in **Panels** puts it all back. The panel of a running test always stays open.
- **The radio network, on the launch page.** Radios on another network than 10.223.x.x? Pick **Another network** and type
  it. FLARE finds the Ethernet adapter the radio is plugged into, and one click on **Set this laptop's address** does the
  rest. **Put back** returns the adapter to what it was. Wi-Fi and the adapter that carries your internet are never
  touched.
- **A launch page that shows the plan.** What starts, on which network and where the results go, always next to
  **Start**.
- **Test reports that read in a minute.** The result in one line, the LQT steps as a matrix you can click, then a page
  per test: what passed, what didn't and why, each figure against its limit, the graphs and the track. Still one file
  that opens on any computer, with no internet.
- **Noise surveys as a graph,** and the result of every LQT step right in the list of tests.

## Good to know

- **Setting the address asks for permission.** Your computer shows its own prompt. Say no, and nothing changes.
- **Moved to another radio network?** Run the setup once more, so the firewall lets the drone's video in from there
  (Windows: `setup\setup-windows.bat`; Ubuntu: `bash setup/setup-linux.sh`).
- **On a Mac,** `setup/connect-radio.command` starts FLARE straight away now. It no longer asks for a network service
  first: the launch page takes care of it.

## Updating

- When the dashboard offers v19.9, press **Install** (it waits until no test is running). Your settings, ffmpeg and
  the Pi's test videos come along, and your sessions carry on. The update restarts straight into the session you
  had open; the new launch page shows from the next start.
- **Coming from v19.0?** Run your setup once more in the new `flare-v19.9` folder (Ubuntu: `bash setup/setup-linux.sh`;
  Windows: `setup\setup-windows.bat`) so the radio adapter's profile and the firewall rules carry the FLARE name.
  Everything keeps working under the old names until you do.
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
