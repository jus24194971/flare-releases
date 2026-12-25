# FLARE releases

**FLARE** (Flight Link Analysis & Range Evaluation) is a field kit for range and antenna tests of Mesh Rider radio
links. It runs on the ground-station laptop wired to the radios: it polls every radio in the mesh once a second,
receives the drone's video and control streams, runs the Link Qualification Test (LQT), noise surveys and iperf3 on
the radios, and keeps everything in a local database with an HTML report. Python 3.9+ from python.org or the system,
nothing else to install.

This repository only publishes FLARE's releases.

## Install

Get the archive for your laptop from [flare.doodlelabs.dev](https://flare.doodlelabs.dev/#platforms) or from the
[latest release](../../releases/latest): Windows takes `flare-vX.Y.zip`, Mac and Ubuntu take `flare-vX.Y.tar.gz`.

| Laptop | Archive | First time | Every time |
| --- | --- | --- | --- |
| Windows 10 or 11 | `flare-vX.Y.zip` | Extract All, then `setup\setup-windows.bat` | double-click `run-windows.bat` |
| Mac (macOS 11 or newer) | `flare-vX.Y.tar.gz` | double-click to unpack, then `setup/setup-mac.command` | `setup/connect-radio.command` |
| Ubuntu 22.04 or newer | `flare-vX.Y.tar.gz` | `tar xzf flare-vX.Y.tar.gz && bash flare-vX.Y/setup/setup-linux.sh` | the FLARE icon |

FLARE doesn't come from an app store, so the first time, your browser and your laptop ask whether you trust it. That's
expected, and the steps below say what to click. Every script in the kit is plain text: read one before you run it if
you like. `docs/README-FIRST.txt` in the kit is the operator's full first-run sheet. Radios on another network than
10.223.x.x? Type it on FLARE's launch page, and FLARE sets this laptop's address to match. No radios at hand? Press
**Start a practice** there: simulated radios and a guide through your first test.

### Windows 10 or 11

1. **Download** `flare-vX.Y.zip`. If your browser says it isn't commonly downloaded, keep it (Edge: **⋯ › Keep ›
   Show more › Keep anyway**).
2. **Unpack it:** right-click the `.zip` › **Extract All**. Run nothing from inside the `.zip`.
3. **Set up once:** in the new `flare-vX.Y` folder, open `setup` and double-click `setup-windows.bat`. It installs
   Python from python.org if it's missing and lets Python through the Windows Firewall. Answer its prompts with
   **Yes**.
4. **"Windows protected your PC"?** Click **More info**, then **Run anyway**.
5. **Start it,** now and every time after that: double-click `run-windows.bat` in the kit folder. FLARE's launch page
   opens in your browser.
6. **The first time, give this laptop its address:** on the launch page, under Radio network, click **Set this
   laptop's address** and answer Windows with **Yes**. FLARE never touches Wi-Fi or the adapter that carries your
   internet.

### Mac (macOS 11 or newer, Apple silicon or Intel)

1. **Download** `flare-vX.Y.tar.gz` and double-click it in Finder to unpack it. Safari may have unpacked it already.
2. **Set up once:** in the new `flare-vX.Y` folder, open `setup` and double-click `setup-mac.command`. It installs
   Python from python.org if it's missing and gives the Ethernet adapter the radio plugs into `10.223.0.100`. It asks
   for your Mac password, and never changes the adapter that carries your internet unless you type `yes`.
3. **"Apple could not verify..."?** macOS blocks the first double-click on a script from the download. Click
   **Done**, open **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to the file's
   name, then double-click it again. Setup clears that flag from the rest of the kit, so it happens once.
4. **Python wants to find devices on your local network?** Click **Allow**: that's how FLARE reaches the radios.
5. **Every time after that:** double-click `setup/connect-radio.command`.

### Ubuntu 22.04 or newer

1. **Download** `flare-vX.Y.tar.gz`, then right-click it › **Extract Here**.
2. **Set up once:** open the new `flare-vX.Y` folder, right-click an empty spot › **Open in Terminal**, and run
   `bash setup/setup-linux.sh`. It asks for your password: it installs ffmpeg and Python's window toolkit from
   Ubuntu's own software, and gives the radio's Ethernet adapter a network profile of its own, "FLARE radio"
   (`10.223.0.100`, no router). It never changes the adapter that carries your internet unless you type `yes`.
3. **Pick the radio's adapter** when it asks. Best is a USB Ethernet adapter just for the radio: it takes
   `10.223.0.100` on whatever network it's plugged into.
4. **Every time after that:** click **FLARE** in Show Apps. If the desktop icon shows a cross, right-click it ›
   **Allow Launching**.

## Updates

A running kit looks up the latest release here when it starts (one request; offline it just carries on). When a newer
one is out, the dashboard says so. Nothing installs until the operator presses **Install**, and never while a test is
running or before a run has wrapped up (radios back home, drone radio logs saved). The new version is unpacked next to
the current one, with its `config.json` copied over; **Restart** starts it, and the session and its data carry on
(they live outside the kit folder). From then on the new kit's `config.json` is the one that counts. To go back,
delete `NEWER_KIT.txt` in the old kit's folder and start that one in a new session (an older kit may not read
everything a newer one recorded); on Ubuntu, also run `bash setup/setup-linux.sh` once in the old kit's folder, so the
FLARE icon starts it again.

## Checking a release yourself

Every release has `manifest.json` (each archive's size and SHA-256) and `manifest.sig` (Ed25519 signatures of
`manifest.json`, in hex, one per line - more than one only while a new release key comes in). Kits install a release
only if a signature matches a key they trust; the first line is by this public key
([`release-key.pem`](release-key.pem)):

```
70256d91110a77ce785de9be5dd3530dd0ed4b05a736f00ef946eafe11a757a6
```

With OpenSSL 3:

```bash
head -n 1 manifest.sig | xxd -r -p > manifest.sig.bin
openssl pkeyutl -verify -pubin -inkey release-key.pem -rawin -in manifest.json -sigfile manifest.sig.bin
sha256sum flare-v*.tar.gz flare-v*.zip        # compare with manifest.json
```
