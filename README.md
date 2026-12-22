# PIX Web v0.2.2

A lightweight, static Web Bluetooth controller for the [PIXEL](https://github.com/zh1gr/pix) ESP32 companion devices. No backend, build step, framework or cloud data storage is required.

Live controller: https://zh1gr.github.io/pix/

## Getting started

1. Flash a PIXEL with compatible firmware (v0.6.8.0 for OTA; v0.6.7.4 remains supported).
2. Open the controller on an HTTPS page. On desktop/Android, use a Web Bluetooth-compatible browser; on iPhone, use Bluefy (the tested route for this project).
3. Select a PIXEL, pair using the six-digit PIN shown on its OLED (enter all digits without a space) and wait for connection.
4. Choose a local action, face expression, custom text or a group event. RGB controls are displayed only on a board reporting RGB capability.

## Persistent device profile

With firmware v0.6.7.0+, connect and open **Профиль**. Read the device's current values; enter a display name (up to 32 Unicode code points / 64 UTF-8 bytes; blank restores ID), EN/RU/ES/KK language, six character sliders or MAC-derived traits, and an automatic or fixed background mood. Eight presets are included. Save the complete profile, then the controller reads it back. Settings survive power loss via the separate NVS profile record. Restore defaults without deleting social memory.

The Bluetooth scan name and network address remain stable. The controller always shows the stable six-character ID separately from the name. Firmware v0.6.7.3+ periodically broadcasts the display name as optional public PN metadata; updated neighbors show it during dialogue after receiving the complete name, older units show the code. The OLED shows the ID periodically even when renamed. Names arrive opportunistically, not as a guaranteed instant update. Temporary local/group emotions remain independent. The profile tab is hidden on older firmware; failed reads do not disable the other controls.

## Custom drawings

With firmware v0.6.7.1+, open **Рисунки**. Draw a monochrome 64×28 bitmap using the pen or eraser, with undo/redo, invert, a face template and OLED preview. Choose one of eight persistent slots, set an optional name (24 UTF-8 bytes), and save. Load a saved drawing, edit, delete, or show it for 1–30 seconds. The footer remains untouched. Upload uses four 56-byte pieces and an explicit checked commit; interrupted transfers do not overwrite the previous slot. Drawings are static and do not alter personality. With v0.6.7.4+, use **Показать всей сети** to show a saved slot across known neighbors. The device transfers missing fragments by content ID and recipients verify the bitmap before READY; a repeat from their RAM cache avoids bitmap transfer. Preparation + COMMIT can take up to 70 seconds. Missing READY cancels before COMMIT. Older known participants can cause cancellation. Received drawings do not overwrite persistent slots. The button is hidden on firmware without the new capability.

## Firmware updates (v0.6.8.0+)

The first upgrade from v0.6.7.4 requires one **USB** installation with the new firmware repository's custom partitions.csv. Do not erase all flash; check preservation of NVS on one device first. The tab **Обновление** shows device chip, display type and inactive app-partition capacity (1984 KiB for the migration layout).

1. Connect the device using its PIN. Use a stable power supply.
2. Select **Проверить версии** to load the public manifest from https://raw.githubusercontent.com/zh1gr/pixel/ota/manifest.json. The firmware repository's workflow creates the ota branch on explicit publish. Only compatible chip/display files are listed. Alternatively choose a local application .bin; local file takes priority.
3. Confirm the upgrade. Web validates size, chip header, embedded PIXEL target/version marker and SHA-256 (release file against manifest). The local file must be trusted; SHA-256 is not a publisher signature.
4. The device receives chunks over BLE, verifies the complete image before separately activating it and restarts. Keep the page foregrounded until completion; no server or Android Studio is needed. Reconnect and verify the exact version. Cancellation or disconnect before activation keeps the working app active. A timeout after activation means result unknown until reconnect.
5. Manual rollback is available only when the device knows a previous activated image is preserved; a new download revokes that previous-slot record before writing. Automatic bootloader rollback is conditional on the ESP-IDF/Arduino bootloader configuration and has not been hardware-tested.

The OTA service uses characteristics 0006/0007 and Info byte 32 = 1. Old firmware keeps working, without the OTA tab. Device-level validation does not rely solely on the browser. The first OTA and GitHub Actions build were confirmed by the user; interruption, rollback and Bluefy OTA throughput still require hardware confirmation. New RC builds target C3 only, both OLED panels. The Web mock tests validate protocol and simulated transfer, not real Bluetooth.

## Diagnostics (v0.9.0.0+)

Connect a C3, open **Диагностика**, and select **Прочитать**. The read-only report includes firmware/network versions, boot ID, uptime, reset reason, free/minimum heap, measured chip temperature/peak, direct and total neighbors, radio/dialogue counters, social memory save status and hashes. Select **Запомнить замер** to store a baseline locally by stable device MAC, then read again after one hour, 24 hours or a restart. It compares the last successfully saved NVS checksum from the baseline to the checksum of the record loaded at boot. A different checksum can indicate a more recent save, not necessarily data loss. A repeating boot ID and increasing uptime indicate no detectable reboot; not proof of zero brief freezes. Chip temperature is not case temperature. No data is uploaded to a server. Local storage may be unavailable in some browsers; in that case the baseline lasts until the page closes. The legacy connection troubleshooting panel remains independent.

Authenticated read characteristic 0008 (80 bytes, schema 1); Info byte 33 = 1 (34-byte Info). Older firmware hides this tab. See the firmware README for binary layout. This does not change the existing command/receipt, OTA, or mesh protocol.

## Publish on GitHub Pages

Copy **index.html**, **README.md** and **LICENSE** to the root of the GitHub repository. Commit and push. In repository Settings → Pages, choose deployment from the branch containing these files, using the root folder. Open the published HTTPS URL; refresh if the browser has cached the older version. No extra build or dependency installation is necessary.

## Group behavior

On v0.6.6.0+, the default confirmed mode supports group actions, group text and all 12 existing moods. PREPARE collects READY from the neighbors known at request time; a missing READY cancels the event. COMMIT is followed by ACK from recipients. ACK confirms acceptance of the commit, not physical display; partitions and packet loss can still cause partial execution. The status bar reports the phase and counts. With v0.6.7.2+, the maximum preparation + commit budget for up to four neighbors is 28 s for action/mood and 32–41 s for text; more neighbors increase the budget. The start is scheduled earlier when every READY arrives. During PREPARE, the status shows time until cancellation (not time until launch); during COMMIT, time until launch. Missing READY count is logged. Earlier firmware retains the 20 s / 24–33 s budget and its previous countdown semantics. The compatible (unconfirmed) mode remains available for mixed firmware for action and text. Group custom drawings (v0.6.7.4+) always use confirmed mode and a preparation + commit budget of up to 70 seconds; incomplete drawings cannot produce READY.

### Legacy group mode

- Group actions: start after about 20 seconds.
- Group text: 48 UTF-8 bytes max; 20–25 seconds on firmware v0.6.5.8+, 45 seconds on v0.6.5.7. The exact countdown depends on fragment count.
- Local text: up to 96 UTF-8 bytes. Screen fonts support EN/RU/ES/KK; emoji availability is limited.
- The connected device broadcasts events and other compatible PIXELs relay them. Manual group events take priority over ordinary activity on devices that receive them.
- The receipt accepts/schedules a command; it is **not** delivery confirmation from every device. The network is bounded best effort; incomplete text is discarded. Older firmware remains usable, but unsupported controls are hidden/disabled.

## BLE interface

GATT v1 service: `a7e10000-7c9d-46c8-b330-6a85734b5000`. Command / receipt / info use suffixes 0001/0002/0003 respectively, with the rest of the UUID unchanged. Opcodes 1–8: ping, action, mood, text, RGB, clear, collective action, collective text. Capabilities are read from Info/Receipt, including bit 7 (fast group text timing); original packet encodings retained. Opcodes 9–11 add confirmed action, text and mood. Info's optional extension (27 bytes total) reports confirmation support and transaction status. Older Info (16 bytes) remains supported. Profile capability: byte 27 = 1 (Info length 28). Characteristic 0004 returns the authenticated versioned 11–75 byte profile. Opcode 12 writes the same profile; opcode 13 restores defaults. Both use duration 0. Drawings: Info bytes 28–29 (slot count 8 / occupied mask); characteristic 0005 holds the selected read page. Opcodes 14–19: begin, chunk, commit, show, delete, select read page. Only show uses duration 1–30 among opcodes 14–19. Info byte 30 = 2 (31-byte Info) identifies the updated timing/countdown semantics in firmware v0.6.7.2. Info byte 31 = 1 (32-byte Info) advertises group drawing support. Opcode 20 requests confirmed group playback of a saved slot (one payload byte, 0–7, duration 1–30 s); no bitmap is sent by Web in this command. Older lengths remain supported. Old GATT packets stay unchanged.

## License

Copyright (c) 2026 zh1gr (PIXEL project).

Licensed under [GNU General Public License v3.0 only](LICENSE), with the following attribution term under GPLv3 §7(b): preserve the reasonable attribution notice “PIXEL — original project by zh1gr, https://github.com/zh1gr/pix” and the copyright notice in redistributed source or its accompanying legal notices. Mark modified versions as modified. A link to the original project in the distribution documentation is sufficient for attribution. Please notify the original project of interesting forks or changes through GitHub Issues or pull requests; notification is encouraged, not an additional license condition. No warranty. Third-party dependencies retain their own licenses.
