# FLARE v19.12

FLARE now knows the ground between you and the drone, and the numbers your mission needs. It warns you before a hill ends
the view, tells you the moment a figure leaves the limits you set, and shows how a flight held up against theory.

## What's new

### The ground between you and the drone

- **Line of sight, live.** A new panel draws the ground between the ground station and the drone from the side, with the
  signal's path over it and how many meters of room it has at the tightest place. It says "Clear view", "Close to the ground"
  or "Behind the ground" in so many words.
- **A warning before it happens.** "Line of sight ends in 680 m on this heading - climb 110 m to keep it." It speaks up again
  when the drone goes behind the ground and when it is back in view.
- **Blind spots on the map.** The places the ground hides are hatched on the map, for the height the drone has now or one
  you pick. So you can see where a flight will lose the link before you fly it.
- **The report says why.** Each drop in the signal comes with its answer: behind a rise, how far out and for how long, or with
  a clear view, so look somewhere else. The stretches behind the ground are hatched on the graphs, so a drop and its reason
  line up.
- **Works at a site without internet.** While the laptop is online FLARE fetches the ground heights around your ground station
  by itself. Flying somewhere else tomorrow? Move the map there and press **Get the map's area**.

### Your own alert limits

- **You set the limit, FLARE watches it.** The new panel "Alert limits": pick a figure, say below or above, type the number.
  Signal below -75 dBm. Video loss above 0.5 %. Battery below 40 %. Height above 120 m. When a figure stays past its limit for
  3 seconds (or as long as you say), you hear a tone and see what happened: "Signal -84 dBm, limit -75 dBm".
- **Set them on the laptop or on the web.** Both show the same list. Change it in two places at once and each change counts.
- **Twenty figures to pick from, plus your drone's own.** The link, the video, the control link, the drone's telemetry and the
  room over the ground. And any value your drone sends, by the name you gave it: a payload's temperature, a tank's level.
- **One alert for one problem.** A failing link takes the rate, the video and the signal down together. FLARE says so once,
  with everything that's out, and speaks up again when it's all back.
- **Every test keeps score.** Your limits are lines on the live graphs. The test list says "Within" or "2 out", and the report
  has each limit with how often it was passed, for how long, and the worst value.
- **Pick your sounds.** Open "Sounds on this computer" on the same panel to silence single alerts, or to hear what each one
  sounds like. A silent alert still shows.

### Your flight against theory

- **Compare with theory in ATLAS.** That's a new button under a flight's map in the report. It opens Doodle Labs' coverage
  planner in your browser with your flight on it: what the radios heard next to what the link budget says they should. The
  flight travels inside the link and stays in your browser; no server gets it. (Real flights only: the simulator's hills are
  made up.)

All of it travels along: exports carry it, Import reads it back, and the FLARE cloud shows the same panels and report.

## Good to know

- **The ground is a guide, not a guarantee.** The heights are points about 30 m apart. They know hills and valleys, not every
  tree or building. Trees on the way? Type their height on the panel and FLARE counts them in.
- **FLARE needs to know where both ends are.** The drone's position comes from its telemetry or its radio's GPS (new in v19.10),
  the ground station's from its radio's GPS or one click on the map card.
- **Set the ground antenna's height** on the panel. FLARE starts with 2 m; a taller mast sees further.
- **Where the heights come from:** a public, free service on the internet (Terrain Tiles on Amazon's open data). It sees
  which area you asked for, never your flight. Don't want that? Put `"terrain": "off"` in `config.json`.
- **A limit never changes an LQT result.** The LQT keeps its own pass criteria. Your limits are for you. During an LQT FLARE
  judges the steps, not the retuning in between. A noise survey isn't judged; the panel says "On hold" until it's over.
- **No reading, no alarm.** With the link gone nobody measures the signal, so there's nothing to judge; "Drone link lost" has
  that covered. A video stream that stops by itself is the exception: it counts as 0 Mb/s and 0 fps. Stop it yourself and
  FLARE stays quiet.
- **Your limits stay with you.** They belong to the session, and your next session starts with them.
- **A session you set up before this version** keeps the panels you picked. Add "Line of sight" and "Alert limits" under
  **Panels**.

## Updating

- When the dashboard offers v19.12, press **Install** (it waits until no test is running). Your settings, ffmpeg and the Pi's
  test videos come along, and your sessions carry on.
- **Coming from v19.9 or older on Windows, or on Ubuntu with the ufw firewall on?** Run the setup once more in the new
  `flare-v19.12` folder, so that the drone's telemetry gets in (Windows: `setup\setup-windows.bat`; Ubuntu:
  `bash setup/setup-linux.sh`).
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
