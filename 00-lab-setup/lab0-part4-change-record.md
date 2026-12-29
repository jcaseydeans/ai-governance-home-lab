# Lab 0, Part 4 – Change Record: Moving the Local AI Model to the Mac Mini

I moved Lakeside Pay's local AI model (llama3.2, run by Ollama) off my everyday Windows laptop and onto a dedicated, isolated Mac mini running Linux Mint. This record lists every change, the controls I put in place, the evidence for each one, and what's still open.

**Status:** Implemented, with one open finding (the Fusion Drive SSD) that has an approved fix scheduled as a follow-up change.

---

## Why

- **Separation:** the model was running on the same laptop I use for email, banking and everything else. A dedicated machine keeps lab testing away from my personal data.
- **Timing:** Labs 1, 3 and 4 document, configure and test the system where the model runs. Moving it now means I don't have to redo that work later. This was originally planned for Lab 7; Lab 7 is now monitoring and incident response only.
- **Cost:** a measured speed test showed the move costs about 9% in speed (see Performance below), which is acceptable.

## Scope

| In scope | Out of scope |
|---|---|
| Mac mini (Late 2014): OS install, network, firewall, Ollama, model, snapshots | My main home network (not changed) |
| Laptop: removing the old model, Terminal setting | GitHub account settings (not changed) |
| This repo: evidence folder and `.gitattributes` | |

---

## Changes made

| # | Change | Why |
|---|---|---|
| 1 | Plan change: model moved in Lab 0 Part 4 instead of Lab 7 | Avoid redoing Labs 1, 3 and 4 |
| 2 | macOS erased from the hard drive; Linux Mint 22.3 Xfce installed with full-disk encryption (LUKS) | Supported OS for Ollama; protect data at rest |
| 3 | Broadcom Wi-Fi driver installed offline from the install USB | No Ethernet cable available |
| 4 | **Exception:** the live (test) session briefly joined my main Wi-Fi while testing the driver | See Exceptions below |
| 5 | Mac mini joined the eero **guest** Wi-Fi only | Isolates it from my main network and other devices |
| 6 | All available updates installed (583 packages) | Patch before use |
| 7 | Firewall (ufw) turned on: deny incoming, allow outgoing | Nothing needs to connect in |
| 8 | Ollama 0.40.22 installed manually from its GitHub release, checksum verified (no "download and run" script) | Verify software before installing it |
| 9 | Ollama runs as its own service account (`ollama`, no login) under systemd | Least privilege |
| 10 | llama3.2 downloaded on the mini (Ollama verified its SHA-256 digest) | The model for later labs |
| 11 | Signed in to claude.ai in the mini's browser to copy commands | Avoid typing errors; to be signed out when the part is complete |
| 12 | Timeshift system snapshots set up (rsync) | Roll back a bad update |
| 13 | Laptop: llama3.2 removed (a different model, qwen3.5:4b, was later added for Security+ study) | Model now lives on the mini |
| 14 | Timeshift daily retention raised from 2 to 5 | 2 days was too short to catch a bad update |
| 15 | Design decision: this repo is **not** cloned on the mini, and no GitHub credentials are stored there; evidence moves by USB stick | The mini will be the target in future red-team practice |
| 16 | Laptop: Windows Terminal default switched from Windows PowerShell 5.1 to PowerShell 7 | 5.1 saves files in a format Git and Gitleaks misread |
| 17 | Repo: `.gitattributes` rule so Git never changes evidence files | Keeps the checksums valid |
| 18 | XScreenSaver installed from Mint's Software Manager | Screen lock (configuration to be reviewed) |
| 19 | smartmontools installed (without extras such as a mail server) to check drive health | Needed for the SSD finding; least functionality |

---

## Controls and evidence

All evidence was collected directly from the Mac mini, reviewed for private information, fingerprinted with SHA-256, moved by USB stick, and checked against the fingerprints three times (on the stick, on the laptop, and in this repo).

| Control | What it shows | Evidence |
|---|---|---|
| Firewall | Active; incoming blocked, outgoing allowed | [ufw-status.txt](part4-evidence/ufw-status.txt) |
| Local-only AI service | Ollama listens only on the mini itself (127.0.0.1), not the network | [ollama-listening.txt](part4-evidence/ollama-listening.txt) |
| Service account | Ollama runs as a service, enabled at boot | [ollama-service.txt](part4-evidence/ollama-service.txt) |
| Model inventory | One model installed: llama3.2 | [ollama-models.txt](part4-evidence/ollama-models.txt) |
| Snapshots | Timeshift working, status OK | [timeshift-list.txt](part4-evidence/timeshift-list.txt) |
| Time sync | Clock synced automatically (accurate log timestamps) | [clock-sync.txt](part4-evidence/clock-sync.txt) |
| Drive inventory | Shows both internal drives, including the SSD finding | [disks.txt](part4-evidence/disks.txt) |
| Evidence integrity | Fingerprints for every file above | [SHA256SUMS](part4-evidence/SHA256SUMS) |

Other controls verified during the work, with screenshots kept privately rather than published:
- **Install media:** the Linux Mint ISO matched its published SHA-256 checksum, and the checksum file carried a good GPG signature from the Linux Mint signing key.
- **Ollama download:** its SHA-256 matched the fingerprint published on its GitHub release.
- **Full-disk encryption:** a passphrase is required at every startup; a recovery key is stored offline.
- **Login:** password required (no automatic login).
- **Secret scanning:** the Gitleaks pre-commit hook scanned the evidence before it was committed (no leaks found).

---

## Exceptions

**Live session on the main Wi-Fi.** While testing the Wi-Fi driver, the temporary "live" session from the USB stick briefly connected to my main Wi-Fi instead of the guest network. I disconnected right away. Nothing was installed or saved: live mode runs from memory and is wiped at shutdown. The installed system has only ever joined the guest network.

---

## Findings

**Fusion Drive SSD was never wiped (open – fix scheduled).**
- **What:** this Mac mini has a Fusion Drive: a 1 TB hard drive plus a 128 GB SSD that macOS treated as one drive. The Linux install erased only the hard drive. The SSD still holds part of the old macOS data, unencrypted. Found during the evidence review with `lsblk` (see [disks.txt](part4-evidence/disks.txt)).
- **Risk:** leftover data on media that was assumed to be cleared (data remanence).
- **Root cause:** during the install, the target drive was confirmed from one screen without listing all drives first.
- **Lesson:** list every drive before any disk work.
- **Decision:** reinstall Linux Mint onto the SSD (faster), after a controller-level erase in line with NIST SP 800-88 Rev. 2. Then wipe and encrypt the hard drive and use it to store Timeshift snapshots, so snapshots live on a different drive from the system.
- **SSD health check:** SMART overall health **PASSED**. 2 reallocated sectors, 0 pending sectors, 0 cable (CRC) errors, about 12,100 power-on hours. Healthy enough to use, but worth watching.

---

## Performance

Same model and prompt, three runs each, measuring eval rate (tokens per second):

| Machine | Run 1 | Run 2 | Run 3 | Average |
|---|---|---|---|---|
| Laptop (before) | 8.58 | 7.25 | 9.24 | ~8.4 |
| Mac mini (after) | 7.93 | 7.68 | 7.14 | ~7.6 |

About 9% slower, with steadier results. Limitation: later runs in each session carried chat history, so they weren't fully "cold."

---

## Known limitations

- The system currently runs on the slower hard drive (to be fixed by the SSD reinstall).
- Timeshift snapshots are on the same drive as the system and skip home folders. A snapshot is not a backup, and the 3-2-1 rule isn't met yet. This repo serves as the off-site copy of the evidence.
- Moving evidence by USB is a manual step and could be forgotten.
- The mini hadn't restarted since Dec 15, so some updates may not be fully applied yet.

## Open items

- [ ] SSD reinstall (separate change record)
- [ ] Check for updates and restart the mini
- [ ] Review XScreenSaver lock settings
- [ ] Sign out of claude.ai on the mini
- [ ] Update the lab plan and this repo's front page for the new Lab 7 scope
