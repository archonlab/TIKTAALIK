# TIKTAALIK
### Artificial Life Sandbox · 0.8.0

[!WARNING]
⚠️ TEMPORAL ANOMALIES DETECTED

Motor consequences may be evaluated before physical execution is complete. This can affect sensorimotor learning, prediction accuracy and the acquisition of causal relationships.

Time itself is currently under investigation.

Experimental corrections are planned for v0.9.1.


Run an embodied artificial organism in a shared VR environment. Move objects, draw on the board or explore the forest. Watch sensory input, motor activity and memory updates in Observer on your PC.

| In the forest | Across the table | At the drawing board |
|:---:|:---:|:---:|
| ![Orange body and white figure in a forest clearing](images/forest-a.png) | ![Arm near coloured pieces and a second body](images/table.png) | ![A tree and a figure on the board](images/board.png) |

Archived first-eye views from VR Lab 57. [See both sides of an encounter, the experiments and the robotics roadmap](RESEARCH.md).

**Free for noncommercial use.** You can monetize videos, streams and reviews of Tiktaalik without permission or royalties. Credit Tiktaalik in the content or description. See [English terms](LICENSE.en.md) or [Russian translation](LICENSE.ru.md) before installation.

## What you need

- Meta Quest 3 running the VR Lab APK
- Ubuntu 24.04 x86-64 with Python 3.12 and an Internet connection for initial setup
- A trusted, isolated local network connecting both devices

The headset runs the world and sensors. Observer runs the closed-source cognitive core and stores organism histories. Local traffic is unencrypted and unauthenticated. Keep the ports off the public Internet. Recording is enabled by default. Obtain consent before recording other people.

## Quick start

1. Download both binaries and SHA256SUMS from the GitHub release. In the download directory run `sha256sum -c SHA256SUMS`.
2. Extract the Observer archive and open its directory. Follow README.txt to install the Ubuntu packages, run `./setup.sh` once, then `./observer.sh`.
3. Sideload the signed APK with a trusted installer or run `adb install -r TIKTAALIK-0.8.0-Quest.apk` with USB debugging authorized. If the signature conflicts, stop and back up your data before making changes.
4. Open VR Lab on Quest, check microphone permissions and keep both devices on the same network. In Observer create a new organism or choose a saved one, then start or resume. No USB cable is needed during LAN operation.
5. Stop and save before closing Observer. Back up the entire session folder under `~/.local/share/tiktaalik` or your configured TIK_DATA location.

## Research notes

This release uses synthetic English soundboard clips and a new learning atlas. Symbol IDs are stable, but stimuli differ from earlier builds. PC testing used an exported scene with software rendering and dummy audio. The project author also tested this release on Quest 3. The historical measurements in the research notes are from separate research runs.

## Commercial licensing

Commercial use outside the creator permissions requires a separate written agreement in advance. For commercial games, robotics, product integration or source code licensing, contact [Sergii Derebchynskyi](mailto:the.host.apk@gmail.com). Terms are negotiated individually.

This repository contains release documentation. The core is proprietary. Third-party components retain their own licenses. See notices/ in Observer and assets/legal/ in the APK.

Copyright © 2026 Sergii Derebchynskyi · Norway
