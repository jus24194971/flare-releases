# FLARE v19.10

Your drone can talk to FLARE now. Send it the drone's telemetry and FLARE records where the drone was, how high and how
fast it flew and what its battery did, right next to the radio link. So a dip in the signal comes with its reason.

## What's new

- **Drone telemetry in.** Send it to this laptop, UDP port 14445, and it shows up by itself: position, height, speed,
  heading, battery, flight mode. FLARE reads MAVLink (ArduPilot, PX4), NMEA, gpsd, Cursor on Target, JSON and plain
  `name=value` lines, and tells them apart without a setting. It only listens. It never sends the drone anything.
- **Your own values too.** A payload temperature, a tank level, a camera state: send any name with any value and FLARE
  shows it and keeps it. Numbers get a graph of their own, live and in the report.
- **No GPS in your radios? No problem.** The drone's telemetry gives its position, and one click sets the ground station:
  where the drone stands before take-off, or latitude and longitude typed in. The distance fills in by itself.
- **A new panel, "Drone telemetry".** Who sends, how fresh it is and every value, with the exact address to send to and the
  steps for QGroundControl, Mission Planner and the drone's own computer.
- **The map follows the drone.** Its path in the colors of the signal, its heading, its height, a line to the ground station,
  and "last seen" with the time when it goes quiet.
- **See what the signal went with.** The live graphs and the report show the drone's height, speed, battery and your own values
  under the signal, over the same time. Explore draws the signal against any one of them.
- **It travels along.** Exports have a `telemetry.csv` per test and the drone's track for your map tools, Import reads them back,
  and the FLARE cloud shows the same panel, map and report.

## Good to know

- **Windows, and Ubuntu with the ufw firewall on: run the setup once more.** An update does not touch your firewall, so without
  it the telemetry stays outside (Windows: `setup\setup-windows.bat`; Ubuntu: `bash setup/setup-linux.sh`).
- **A session you set up before v19.10** keeps the panels you picked. Add "Drone telemetry" under **Panels**.
- **Keep your ground control software connected as it is.** Let it forward to FLARE, or have the drone send a second copy.
  FLARE does not take the place of its link.
- **Telemetry that crosses the radio link is traffic like any other,** usually well under 100 kilobits a second. FLARE can't
  pause it, so during an LQT run it is on the air next to the test's own load. Switch it off on the drone when you want
  the run on its own.

## Updating

- When the dashboard offers v19.10, press **Install** (it waits until no test is running). Your settings, ffmpeg and the Pi's
  test videos come along, and your sessions carry on. Then run your setup once more in the new `flare-v19.10` folder, as above.
- **Coming from v19.0?** The same setup run also gives the radio adapter's profile and the firewall rules the FLARE name.
  Everything keeps working under the old names until you do.
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
