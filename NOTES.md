# FLARE v19.13

FLARE does a lot by now, so it explains itself: help on every page, a question mark on every panel, guided tours, and a
practice flight that takes you through a whole test without a single radio.

## What's new

### Help, wherever you are

- **A Help button at the top of every page.** What each panel is for, how to run each kind of test, what a result means, and
  what to do when something's off. Type a word to search it: battery, no video, pass, map.
- **A question mark on every panel.** Press it and read what that panel shows. **Show me** takes you right to it.
- **Works without internet.** All of it is on your laptop, so it's there at the test site too.
- **The same on the web.** The FLARE web app has the same help, with topics of its own for sessions, history and sharing.

### Practice first

- **No radios at hand? Start a practice.** It's on the launch page: simulated radios, a drone in flight, its video, and a guide
  that takes you through your first test, from START to the finished report. The guide waits for you at every step.
- **Nothing you press can break anything.** A practice touches no radio and uploads nothing. **End the practice** brings you back
  to the launch page.
- **Good for showing FLARE to someone, too.** The drone flies laps, passes behind a ridge and loses signal there, so there's
  something to see on every panel.

### Guided tours

- **A look around in two minutes.** FLARE offers it once when you're new to a page. You'll find it again under **Help**.
- **On the web too:** the Live page, Sessions, History and Explore each have one.
- **Never in your way.** Nothing opens by itself, and no tour runs during a test.

### Safer while a test runs

- **START and STOP wait during a qualification run or a noise survey.** Before, one click could cut off the step being judged.
- **You see it when FLARE has stopped.** The page turns grey and says from when its figures are, instead of looking live. Start FLARE
  again and the page comes back by itself. If FLARE is waiting on its launch page, it tells you that too.
- **A failing upload says why:** point at "cloud push failing" at the top. Nothing is lost, FLARE keeps trying.

### Past tests, easier to read

- **A session that's over looks like one.** On the web you now see at a glance when it was, how many tests it has, how they went,
  the signal and the furthest distance. Panels with nothing in them stay away.
- **Several days in one session?** Each day has its own button above the graphs, and graphs and reports say which day you're
  looking at.
- **The web app opens on the last session with something in it,** not on a laptop that was only left on.
- **Your markers stand out.** FLARE's own housekeeping notes no longer cover the graphs, and a note that came fifty times is one
  line that says so.
- **Reports leave out what wasn't measured** and say so in a sentence, instead of drawing empty graphs.

### Alert limits, calmer

- **One slow ping is no alarm any more,** and a second without a reading doesn't start the count over.
- **More of your drone's values can have a limit:** its GPS accuracy (HDOP), climb rate, heading and height above sea level.
- **A camera that dies on its own sets off your video limits.** Stopping the stream yourself still doesn't.
- **Take your time typing on the web.** A slowly typed limit no longer leaves its start value behind as a second one.

## Good to know

- **Panels have one name each now,** in the menu, on the page and in the help: Radios, Live graphs, Video, UAV emulator,
  Breadcrumb map.
- **A test you trim afterwards loses its alert limit results.** They were counted over the old times.
- **The practice keeps to itself.** It records into a session called "simulation", which isn't offered for a real test.
- **New topics are marked "New"**, so after an update you can see at a glance what there is to read.

## Updating

- When the dashboard offers v19.13, press **Install** (it waits until no test is running). Your settings, ffmpeg and the Pi's
  test videos come along, and your sessions carry on.
- **Coming from v19.9 or older on Windows, or on Ubuntu with the ufw firewall on?** Run the setup once more in the new
  `flare-v19.13` folder, so that the drone's telemetry gets in (Windows: `setup\setup-windows.bat`; Ubuntu:
  `bash setup/setup-linux.sh`).
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once. Then press **Start a practice**.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
