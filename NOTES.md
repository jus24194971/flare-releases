# FLARE v19.8

FLARE talks to you now. A short tone and a recorded voice tell you what just changed in a flight test, so you can keep
your eyes on the aircraft instead of the laptop.

## What's new

- **The drone link.** You hear **Drone link lost** the moment it drops and **Drone link restored** when it's back.
- **Sense.** When the radios move to another frequency on their own, FLARE says so, then checks that the whole mesh
  followed.
- **Settings, confirmed by every radio.** After a retune, a frequency check, a survey or a Sense hop, **Settings
  validated** means every radio in the mesh has confirmed it. If one hasn't, you hear **Settings not confirmed**, and the
  bar names the radio and why.
- **Each LQT step.** **Step passed** or **Step failed** as the step ends, from the same verdict as the report.
- **The alert bar** under the header has the figures: the frequency, the radios, the reason. The voice never says a
  number.
- **The report** flags a step that Sense moved to another frequency. Pass and fail are judged as before.
- **Sound is yours to switch.** One **Sound** button in the header mutes it all. Your browser plays sound only after
  your first click on the dashboard, and FLARE reminds you until then. With several tabs open, only the one you used
  last speaks. It all works offline: the voice ships with FLARE.

## Good to know

- **Three radios or more?** Pick the GCS and the drone radio on the LQT card. Until you do, the bar under the header asks
  for it, and the alerts stay quiet: FLARE can't tell which link is the drone's.
- **A relay in the mesh?** Set the retune **method** on the LQT card to **Spectrum Manager**. The quick `iw_band` method
  moves the two ends only, so FLARE will tell you the relay hasn't confirmed.

## Updating

- When the dashboard offers v19.8, press **Install** (it waits until no test is running). Your settings, ffmpeg and
  the Pi's test videos come along, and your sessions carry on. The update restarts straight into the session you
  had open.
- **Coming from v19.0?** Run your setup once more in the new `flare-v19.8` folder (Ubuntu: `bash setup/setup-linux.sh`;
  Windows: `setup\setup-windows.bat`) so the radio adapter's profile and the firewall rules carry the FLARE name.
  Everything keeps working under the old names until you do.
- **The drone's Pi:** nothing to do. doodlecam 19.0 is still current.

New to FLARE? Unpack the download, read `docs/README-FIRST.txt` and run the setup once.

License: `LICENSE.txt` in the download. Third-party parts and their licenses: `THIRD-PARTY-NOTICES.txt`.
