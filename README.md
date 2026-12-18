# FLARE releases

**FLARE** (Flight Link Analysis & Range Evaluation) is a field kit for range and antenna tests of Mesh Rider radio
links. It runs on the ground-station laptop wired to the radios: it polls every radio in the mesh once a second,
receives the drone's video and control streams, runs the Link Qualification Test (LQT), noise surveys and iperf3 on
the radios, and keeps everything in a local database with an HTML report. Python 3.9+ from python.org or the system,
nothing else to install.

This repository only publishes FLARE's releases.

## Install

Download the archive for your laptop from the [latest release](../../releases/latest):

| Laptop | Archive | First time | Every time |
| --- | --- | --- | --- |
| Windows | `flare-vX.Y.zip` | Right-click, Extract All | double-click `run-windows.bat` |
| Mac | `flare-vX.Y.tar.gz` | double-click to unpack, then `setup/setup-mac.command` | `setup/connect-radio.command` |
| Ubuntu | `flare-vX.Y.tar.gz` | `tar xzf flare-vX.Y.tar.gz && bash flare-vX.Y/setup/setup-linux.sh` | the FLARE icon |

`docs/README-FIRST.txt` in the kit is the operator's first-run sheet.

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
